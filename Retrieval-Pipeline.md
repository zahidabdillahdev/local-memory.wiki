# Retrieval pipeline

Before each model call, the provider decides whether to prefetch, resolves the active scope, gathers candidates from the enabled channels, fuses and gates them, and builds a context block that fits the character budget.

```mermaid
flowchart TD
    Q[Incoming prompt]:::entry --> T{{Trivial or empty?}}:::core
    T -->|Yes| Z[Skip prefetch]:::opt
    T -->|No| S[Resolve scope and history<br/>Try local or BYOK embedding if enabled]:::core
    S --> L[Lexical · no query vector<br/>FTS5 with LIKE fallback]:::read
    S --> V[Hybrid · query vector available<br/>FTS5 + vector candidates]:::opt
    V --> F[Rank with RRF and anchors<br/>Apply signal gate]:::opt
    F --> G[Optional graph expansion<br/>Apply relative margin]:::opt
    L & G --> A[Select facts<br/>Check history, trust and mirrors]:::read
    S --> U[Find session summaries<br/>Load profile when relevant]:::read
    A & U --> K{{Any facts, sessions or profile?}}:::core
    K -->|No| N[Return no context]:::opt
    K -->|Yes| B[Include pins and linked facts<br/>Remove duplicates and fit to budget]:::read
    B -->|Nothing fits| N
    B -->|Content fits| C[Inject context<br/>Profile, facts and session evidence]:::result

    classDef entry fill:#fabd2f,stroke:#282828,color:#282828,font-weight:bold
    classDef core fill:#282828,stroke:#fabd2f,color:#fabd2f,stroke-width:2px
    classDef read fill:#3c3836,stroke:#83a598,color:#ebdbb2,stroke-width:2px
    classDef opt fill:#282828,stroke:#d3869b,color:#d3869b,stroke-width:2px
    classDef result fill:#b8bb26,stroke:#282828,color:#282828,font-weight:bold
    linkStyle default stroke:#a89984,stroke-width:2px
```

## Steps

1. Trivial, empty, or quiet turns skip prefetch. Cron heartbeats and gateway notification turns are skipped as well.
2. The provider resolves the scope from the working directory and session type, then loads relevant session history and profile state.
3. Candidate retrieval runs FTS5/BM25. When a query vector is available from a configured embedding backend, hybrid retrieval adds vector candidates. Without vectors, FTS5 with a LIKE fallback still works.
4. Fusion uses Reciprocal Rank Fusion with calibrated features: vector weight `0.45`, BM25 `0.30`, importance `0.10`, recency `0.10`, and trust `0.05` by default. Anchors and a signal gate drop weak matches. The relative margin trims candidates that trail a stronger result.
5. Optional channels can add candidates: associative fact-link traversal (default on, `associative_recall_enabled: true`), temporal windows (`temporal_arm_weight`, default `0`), and entity-graph expansion (`entity_graph_weight`, default `0`). None of these channels calls an LLM.
6. Fact selection checks history, trust, mirrors, quarantine state, and feedback. Pinned facts and bounded linked facts are included when they fit.
7. Session summaries and the peer profile are added when relevant. Hybrid fact candidates that score far below the best match are dropped before selection (`prefetch_relative_floor`, default `0.6`; `0` disables), and linked-fact expansion can be disabled with `prefetch_expand_linked: false`. Duplicates are removed and the block is cut to `prefetch_char_limit` (default `6000` characters). If nothing fits, the provider returns no context instead of a partial block.
8. The result carries `evidence_tier` and, when empty, `abstention_reason`.

## Evidence tiers and abstention

| Field | Values | Meaning |
|---|---|---|
| `evidence_tier` | `supported` | Results exist and the top fused signal is strong enough to treat the answer as supported. |
|  | `related` | Results exist but are weaker. Treat them as related context, not a confident answer. |
|  | `none` | No result survived. Read `abstention_reason`. |
|  | `unjudged` | The query was empty or context-loading. No evidence decision was made. |
| `abstention_reason` | `no_candidates` | Nothing matched the query terms. |
|  | `gate_dropped` | Candidates existed but trust, feedback, or score floors dropped them all. |
|  | `relative_margin` | Candidates were trimmed behind a stronger result. |
|  | `evidence_floor` | Candidates were seen but none cleared the evidence floor. |
| `candidate_count` | integer | Candidates considered before the final gate. |
| `top_signal` | float or null | Highest fused ranking signal among returned rows. This is a heuristic ranking signal, not a calibrated probability. |

These fields are additive. Existing result keys and the seven tool schemas do not change.

The `local_memory_search` tool returns the four fields above once at the top level of its JSON response, alongside `ok`, `mode`, `count`, `results`, and `untrusted_notice`. `abstention_reason` is `null` when results survive. CLI `search` output omits these top-level evidence fields; use the tool or `trace` for that layer.

## Search controls and diagnostics

| Control | Effect |
|---|---|
| `diagnostics=true` (CLI `--diagnostics`) | Adds per-row `signals` and `evidence` metadata |
| `token_budget=N` (CLI `--token-budget N`) | Caps estimated tokens after deduplication |
| `related_limit` (CLI `--related N`) | Attaches 0 to 5 linked facts per hit |
| `historical=true` (CLI `--historical`) | Includes superseded facts and change-query predecessors |
| `as_of`, `belief_as_of` | Valid-time and belief-time views |
| `--adaptive-weights` | Opt-in query-profile RRF weights; lexical fallback keeps `min_vector=0.0` |

Search classifies queries as `general`, `historical`, `change`, or `date_range`. Temporal scoring uses `occurred_at`, `learned_at`, and validity dates. Invalid or out-of-range date expressions are ignored. Change queries with superseded history enabled load predecessors through `superseded_by` and mark them with `supersession_of`, while keeping scope, trust, quarantine, and harmful-feedback checks.

## Evaluation

```bash
python3 evals/recall_fixture.py --db ./local-memory-eval.db
python3 -m core.eval_recall --db ./local-memory-eval.db \
  --cases evals/recall_cases.json --warm-latency --json
```

The harness runs against a temporary database and reports recall@1/3/5/10, MRR, nDCG@10, negative pass rate, stale hit rate, duplicate rate, evidence coverage, tokens per recall, cold and warm latency, database size, and peak RAM. See [Recipes](Recipes#7-run-the-recall-evaluation-baseline) for the semantic setup step.

## Inspecting retrieval

```bash
hermes local-memory trace "deploy staging" --json   # channel scores, gate decisions, feedback
hermes local-memory preview "deploy staging" --json # exact next-turn block and budget
hermes local-memory preview --raw                   # verbatim block as sent to the model
hermes local-memory quality --json                  # latency, fallback, empty and gate-drop rates
hermes local-memory search "staging" --related 3    # bounded linked facts per hit
```

The TUI tab `7 Context Preview` shows the same block with per-section budget bars and exclusion reasons. `trace` explains why a candidate was kept or dropped. `quality` aggregates sample, latency, cold and warm metrics, fallback rates, feedback counts, and open conflicts.

## Tuning

| Key | Default | Effect |
|---|---:|---|
| `prefetch_limit` | `5` | Maximum facts injected per turn |
| `session_prefetch_limit` | `5` | Maximum session summaries injected per turn; `0` disables |
| `prefetch_char_limit` | `6000` | Character budget for the recall block |
| `prefetch_relative_floor` | `0.6` | Drop hybrid prefetch facts scoring below this fraction of the best match; `0` disables |
| `prefetch_expand_linked` | `true` | Expand linked facts during prefetch when they fit |
| `evidence_reserve_chars` | `900` | Budget reserved for L2 turn evidence |
| `hybrid_vector_weight` | `0.45` | Vector weight in fact fusion |
| `hybrid_bm25_weight` | `0.30` | BM25 weight in fact fusion |
| `hybrid_importance_weight` | `0.10` | Importance weight |
| `hybrid_recency_weight` | `0.10` | Recency weight |
| `hybrid_trust_weight` | `0.05` | Trust weight |
| `associative_recall_enabled` | `true` | Bounded fact-link traversal during hybrid recall |
| `associative_hops` | `2` | Traversal depth, clamped to 1 or 2 |
| `temporal_arm_weight` | `0.0` | Temporal boost for matching facts and sessions; `0` disables |
| `entity_graph_weight` | `0.0` | Entity-graph boost; `0` disables |
| `multilingual_fallback` | `false` | Indonesian semantic gate fallback |
| `global_coverage_drop` | `true` | Return no context when query coverage is below the gate |

The temporal parser understands common English and Indonesian expressions such as `last week`, `March 2023`, `minggu lalu`, `Maret lalu`, `2 weeks ago`, and `kemarin`. Duration questions like "how many months ago" do not trigger a temporal window. Invalid or extreme expressions are ignored rather than failing the search.

Full key reference: [docs/configuration.md](https://github.com/zahidabdillahdev/local-memory/blob/main/docs/configuration.md).
