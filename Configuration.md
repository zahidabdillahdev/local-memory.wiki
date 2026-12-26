# Configuration

`local-memory` reads `local_memory.json` from the active Hermes profile home, usually `~/.hermes/local_memory.json`. A relative `db_path` resolves against that directory, and environment variables in `db_path` are expanded. The file is written with `0600` permissions. It stores the names of credential variables, never their values.

Use `hermes local-memory setup` for mode changes. Hand editing the file is easy to get wrong, and `setup` keeps the keys aligned with the mode you pick. The settings surface (`CONFIG_SCHEMA` and `read_config_fields()`) reads the same `DEFAULT_CONFIG` source as `local_memory.json`, and the legacy `get_config_schema()` covers all configured keys. Boolean flags accept `true`/`false`, `yes`/`no`, `on`/`off`, and `1`/`0`.

## Embedding modes

| Mode | Downloads | API key | Works offline | When to use |
|---|---:|---|---|---|
| Zero-Download (`fts-only`) | 0 MB | No | Yes | Default. FTS5, temporal windows, graph links, and feedback with no model or network call. |
| BYOK OpenAI-compatible | 0 MB | Your provider key | No | Semantic recall through OpenRouter, OpenAI, Gemini, Voyage, Cohere, Jina, Mistral, Together, or any compatible endpoint. |
| Ollama preset | Model pulled by Ollama | No | Local network only | Semantic recall when you already run Ollama. |
| Local Hugging Face | Model download | No | Yes, after download | Air-gapped semantic recall. Requires the optional `local-embeddings` extra. |

Switching modes preserves facts, history, and links. Only embeddings for future writes use the new backend. After changing model or dimensions, rebuild vectors with `hermes local-memory reindex --force`.

## Core keys

| Key | Default | Description |
|---|---:|---|
| `db_path` | `local_memory.db` | SQLite database path |
| `prefetch_limit` | `5` | Maximum facts injected per turn |
| `session_prefetch_limit` | `5` | Maximum session summaries injected per turn; `0` disables |
| `prefetch_char_limit` | `6000` | Character budget for the recall block |
| `prefetch_relative_floor` | `0.6` | Drop hybrid prefetch facts scoring below this fraction of the best match; `0` disables |
| `prefetch_expand_linked` | `true` | Expand linked facts during prefetch when they fit the budget |
| `session_summary_chars` | `300` | Summary characters per session |
| `session_card_chars` | `250` | Card characters per session |
| `evidence_reserve_chars` | `900` | Budget reserved for L2 turn evidence |
| `skip_builtin_mirrors` | `true` | Avoid duplicating `MEMORY.md` and `USER.md` entries |
| `skip_builtin_imports` | `true` | Skip imported built-in memories during recall |
| `default_importance` | `0.6` | Default importance for new facts |
| `min_trust` | `0.3` | Minimum trust for injected facts |
| `multi_user` | `false` | Derive peer ids from the gateway user |
| `peer_id` | `local-user` | Peer id in single-user mode |
| `workspace_id` | `hermes` | Default workspace |
| `scope_id` | empty | Explicit scope override; empty means automatic or Global |
| `isolate_subagent_writes` | `true` | Subagent captures write only to their `agent:<name>` scope |
| `isolate_cron_writes` | `true` | Cron captures write only to their `task:<id>` scope |

## Scoping and conflicts

| Key | Default | Description |
|---|---:|---|
| `auto_scope` | `true` | Resolve `git:<repo>` or `dir:<folder>` from the working directory |
| `global_categories` | `["user_pref"]` | Categories always written to Global |
| `project_categories` | `["project","decision","tool"]` | Categories written to the active project |
| `conflict_detection` | `true` | Enable the two-stage conflict pipeline |
| `auto_supersede_threshold` | `0.72` | Similarity floor for high-confidence supersede |
| `conflict_review_threshold` | `0.72` | Similarity above which uncertain conflicts go to Pending |
| `conflict_duplicate_threshold` | `0.94` | Similarity for duplicate refresh |
| `conflict_review_mode` | `pending` | `pending` stages ambiguous conflicts; `coexist` stores both |

With auto-scoping on, `user_pref` writes stay Global and project-bound categories follow the active repository or folder. Reads include Global plus the active scope. Use `--scope` for an exact scope and `--all-scopes` for maintenance searches.

Exact and near duplicates refresh the existing row. High-confidence updates retire the old fact with `valid_to`, `superseded_by`, and `supersede_reason`. Ambiguous pairs land in Pending with `conflicts_with: #<id>`.

The retrieval keys, including fusion weights, temporal and entity-graph arms, associative recall, multilingual fallback, and gate thresholds, are documented in [Retrieval pipeline](Retrieval-Pipeline) and in the full [configuration reference](https://github.com/zahidabdillahdev/local-memory/blob/main/docs/configuration.md).

## Recall controls

Search and recall expose a few optional controls without changing the default output shape:

| Control | Where | Effect |
|---|---|---|
| `diagnostics` | `local_memory_search`, CLI `--diagnostics` | Add `signals` and `evidence` metadata to each result row |
| `token_budget` | search tool, CLI `--token-budget N` | Cap estimated tokens after deduplication |
| `related_limit` | search tool, CLI `--related N` | Attach 0 to 5 linked facts per hit |
| `historical` | search tool, CLI `--historical` | Include superseded facts for past-state questions |
| `as_of`, `belief_as_of` | tool and CLI flags | Read valid-time or belief-time views |
| `temporal_arm_weight` | config or `temporal_weight` | Opt-in temporal boost for matching facts and sessions |
| `adaptive_weights` | store option, CLI `--adaptive-weights` | Opt-in query-profile RRF weights for experiments |

`expose_operator_tools` adds `explain`, `improve`, `feedback`, `health`, and `review` tools. `health` and `review` are read-only. `feedback` writes stored retrieval feedback, and `improve` can write because its `dry_run` default is `false`. The `local_memory_search_events` tool accepts `max_chars` (100 to 2000, default 500).

Pending observations keep an extracted expiry in `observations.valid_to`. Approving or auto-accepting carries it into the created fact, and review merges prefer the observation's `valid_to` with fallback to the target fact's.

## Embeddings

Set up a mode from the CLI. The key itself stays in Hermes's secret scope; the plugin reads it through `agent.secret_scope.get_secret` and never reads `.env` files directly.

```bash
# Zero-download default
hermes local-memory setup --embedding=fts-only --yes

# Ollama
hermes local-memory setup --embedding=openai-compatible \
  --preset=ollama --model=nomic-embed-text --yes

# BYOK example (key exported in your shell or Hermes profile)
hermes local-memory setup --embedding=openai-compatible \
  --preset=openrouter --model=openai/text-embedding-3-small
```

Available presets include `ollama`, `openrouter`, `openai`, `gemini`, `voyage`, `cohere`, `jina`, `mistral`, `together`, `fireworks`, and custom `--base-url` endpoints such as vLLM or LM Studio.

Local Hugging Face embeddings need the optional extra in the Python environment that runs Hermes:

```bash
python -m pip install -e ".[local-embeddings]"
hermes local-memory setup --embedding=huggingface \
  --model=BAAI/bge-small-en-v1.5 --dimensions=384 --dtype=float32 --yes
```

Model profiles cover Qwen3, BGE, Arctic, Nomic, E5, and EmbeddingGemma. `google/embeddinggemma-300m` is gated on Hugging Face and needs a license acceptance plus predownload.

## Extraction and consolidation

| Key | Default | Description |
|---|---:|---|
| `auto_capture` | `true` | Capture durable facts from user turns |
| `auto_capture_min_confidence` | `0.75` | Auto-capture confidence threshold |
| `llm_extraction` | `false` | Use structured LLM extraction instead of rules |
| `llm_extraction_min_confidence` | `0.65` | Minimum extraction confidence |
| `llm_extraction_max_observations` | `8` | Maximum observations per turn |
| `llm_auto_accept` | `true` | Auto-accept high-confidence observations |
| `llm_auto_accept_min_confidence` | `0.85` | Auto-accept threshold |
| `query_rewrite_on_empty` | `false` | Allow one LLM rewrite for `ask` when evidence is empty |
| `consolidation_enabled` | `true` | Enable Dream-lite consolidation |
| `consolidation_interval_hours` | `24` | Consolidation cadence |
| `consolidation_merge_similarity` | `0.84` | Near-duplicate merge threshold |
| `consolidation_contradiction_similarity` | `0.72` | Contradiction candidate threshold |
| `proactive_evolution_enabled` | `true` | Queue post-write fact evolution |
| `proactive_evolution_max_links` | `3` | Maximum new or reinforced links per evolved fact |
| `proactive_evolution_min_similarity` | `0.68` | Vector similarity floor for evolution candidates |
| `proactive_evolution_lexical_min_similarity` | `0.40` | Lexical similarity floor when vectors are unavailable |
| `representation_enabled` | `true` | Build a peer profile representation |
| `representation_llm_enabled` | `false` | Use the auxiliary LLM for profiles |
| `representation_max_facts` | `12` | Facts per profile |

Post-write evolution links a new active fact to a few same-owner, same-scope neighbours with typed relations: `refines`, `supports`, `mitigates`, `related`. It runs in the background and skips pinned, retired, and quarantined facts.

Maintenance jobs wake on a count or time trigger. `dream_trigger_pending_facts` defaults to `25` and `consolidation_trigger_pending_observations` to `50`. Setting a threshold to `0` restores interval-only scheduling.

## Capture, retention, and backups

| Key | Default | Description |
|---|---:|---|
| `session_summary_llm` | `true` | Use the auxiliary LLM for session summaries |
| `auto_backfill` | `true` | Import old sessions from `state.db` once |
| `purge_on_session_delete` | `false` | Purge archived turns when a session is deleted |
| `event_retention_days` | `0` | Delete old events; `0` keeps forever |
| `max_events` | `0` | Maximum archived events; `0` is unlimited |
| `auto_backup` | `true` | Create verified periodic backups |
| `backup_dir` | `backups/local-memory` | Backup directory |
| `backup_interval_hours` | `24` | Minimum hours between backups |
| `backup_keep` | `7` | Backup files retained |

`event_retention_days` and `max_events` both default to `0`, which keeps events forever. Recommended starting values are `90` days and `50000` events. `doctor` prints an advisory while both are unbounded. Nothing is pruned unless you set a positive limit.

## Operational commands

```bash
hermes local-memory doctor --json
hermes local-memory status --json
hermes local-memory stats --json
hermes local-memory health --json
hermes local-memory quality --json
hermes local-memory scopes --json
hermes local-memory backup --verify latest
hermes local-memory tui
```

The full key list, model profiles, retention passes, and maintenance triggers are in [docs/configuration.md](https://github.com/zahidabdillahdev/local-memory/blob/main/docs/configuration.md).
