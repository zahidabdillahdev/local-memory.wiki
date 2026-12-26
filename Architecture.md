# Architecture

`local-memory` runs as an in-process Hermes plugin backed by one SQLite file. It has no daemon, no server, and no external scheduler. Hermes hooks call the provider directly, and bounded maintenance jobs run on an in-process job worker that the provider starts.

```mermaid
flowchart TD
    H[Hermes Agent<br/>Hooks + 7 default tools]:::entry --> P[local-memory<br/>In-process provider]:::core
    P --> W[Capture turns<br/>Archive events and apply rules]:::read
    P --> M[Memory tools<br/>Read and write scoped facts]:::read
    P -.-> J[Background worker<br/>Queued extraction and upkeep]:::opt
    W & M & J --> D[(Single SQLite file<br/>WAL · 0600 · schema v23)]:::core
    D --> R[Read within scope<br/>Global · project · agent · task]:::read
    R --> A[Automatic prefetch<br/>Facts, sessions and profile]:::read
    R --> S[local_memory_search<br/>Lexical or hybrid fact search]:::read
    A --> C[Prompt context<br/>Limited by character budget]:::result
    S --> E[Results and evidence tier<br/>Reason if no match]:::result

    classDef entry fill:#fabd2f,stroke:#282828,color:#282828,font-weight:bold
    classDef core fill:#282828,stroke:#fabd2f,color:#fabd2f,stroke-width:2px
    classDef read fill:#3c3836,stroke:#83a598,color:#ebdbb2,stroke-width:2px
    classDef opt fill:#282828,stroke:#d3869b,color:#d3869b,stroke-width:2px
    classDef result fill:#b8bb26,stroke:#282828,color:#282828,font-weight:bold
    linkStyle default stroke:#a89984,stroke-width:2px
```

## Components

Hermes Agent integrates through lifecycle hooks and seven default tools: `local_memory_search`, `local_memory_add`, `local_memory_update`, `local_memory_forget`, `local_memory_record_outcome`, `local_memory_search_sessions`, and `local_memory_search_events`.

The provider orchestrates capture and recall inside the Hermes process. It resolves scopes, runs retrieval, writes facts, queues background jobs, and enforces the context budget. The repository-root `__init__.py` stays the public provider entrypoint with `handle_tool_call()` as the single dispatcher; tool handlers live in `core/provider_tools_facts.py`, `core/provider_tools_retrieval.py`, `core/provider_tools_review.py`, and `core/provider_tools_admin.py`, with schemas in `core/provider_tool_schemas.py`, config helpers in `core/provider_config.py`, and shared imports in `core/provider_common.py`. `core/store.py` is the public `MemoryStore` entrypoint composed from `core/store_schema.py`, `core/store_facts.py`, `core/store_search.py`, `core/store_graph.py`, and `core/store_admin.py`, with shared helpers in `core/store_common.py`.

One SQLite file holds the durable state: facts, fact history, links, outcomes, events, event chunks, observations, session summaries, embeddings, retrieval feedback, jobs, recall metrics, and scopes. The file uses WAL mode and `0600` permissions. Schema v23 is the current version. It adds a nullable `observations.valid_to` column so extracted expiry times survive the pending-observation queue.

The background worker runs bounded jobs: extraction, post-write fact evolution, dream, consolidation, session summaries, and retention. Jobs use leases, heartbeats, stale-job recovery, and dead-letter handling, so a crashed process does not leave a job running forever.

Optional embeddings are plain HTTP calls to the endpoint you configure. In the default `fts-only` mode, no endpoint is called and no model is loaded.

## Capture and recall

Capture stores redacted turn events and extracted observations, then resolves them into facts through duplicate, conflict, and quarantine checks. Conflicts that cannot be decided automatically go to Pending for review. Recall is read-only and runs before the model call. It resolves the active scope, queries lexical FTS5 and optional vector candidates, fuses the lists, applies the signal gate, and builds the context block within `prefetch_char_limit`.

The default tool surface stays at seven tools. Operator commands live in the CLI and TUI. Setting `expose_operator_tools: true` adds explain, improve, feedback, health, and review tools. Health and review are read-only; feedback writes stored feedback, and improve can write because `dry_run` defaults to `false`.

## Scopes

| Scope | Used for | Default write behavior |
|---|---|---|
| `global` | Durable preferences and decisions shared across projects | `user_pref` writes stay Global |
| `project:<slug>` | Repository or folder context from `git:<repo>` or `dir:<folder>` | `project`, `decision`, and `tool` categories |
| `agent:<name>` | Subagent-private memory | Isolated by default (`isolate_subagent_writes: true`) |
| `task:<id>` | Cron and scheduled task memory | Isolated by default (`isolate_cron_writes: true`) |

Reads include Global, the parent project, and the active agent or task scope. Writes from subagents and cron tasks stay in their own scope. `hermes local-memory promote-scope <fact-id> --to global --reason "..."` promotes a verified finding and records the change in `fact_history`.

## Fact lifecycle

```mermaid
stateDiagram-v2
    direction LR
    [*] --> active: remember
    active --> active: reinforce / feedback
    active --> superseded: new fact supersedes
    active --> retired: forget
    superseded --> retired: cleanup
    retired --> forgotten: purge source
    forgotten --> [*]: hard delete

    classDef live fill:#b8bb26,stroke:#282828,color:#282828
    classDef hist fill:#fabd2f,stroke:#282828,color:#282828
    classDef gone fill:#282828,stroke:#d3869b,color:#d3869b
    class active live
    class superseded,retired hist
    class forgotten gone
```

`active` facts are current. Reinforcements and feedback update trust and recall counters.

A `superseded` fact was replaced by a newer fact, with `valid_to`, `superseded_by`, and `supersede_reason` set. History stays queryable through historical searches, change queries with superseded lineage enabled, or an enabled temporal arm.

A `retired` fact was forgotten or archived. Soft archive keeps provenance in `fact_history`.

A `forgotten` fact had its source purged. The remaining row is a tombstone.

Hard delete removes the row together with history, links, outcomes, and vectors. `PRAGMA secure_delete=ON` clears freed pages.

Pinned rules are protected. `local_memory_forget` returns `FACT_PINNED` instead of deleting them, and stale archival skips pinned facts as well.

## Storage and backups

All durable state is one SQLite database with WAL and `0600` permissions. Backups use `hermes local-memory backup`, keep SHA-256 sidecars, and store in a `0700` directory. Restore is a dry run until `--yes`. `--replace` creates a verified safety backup first and refuses while another process holds the database file.

Migrations are transactional and additive. Schema v22 changed two FTS triggers so they fire only when indexed columns change. Schema v23 adds `observations.valid_to` without rewriting existing rows. Existing databases open and upgrade in place without data loss.

## Optional cold path

`session_summary_llm` defaults to `true` and sends a redacted, capped transcript to the configured Hermes model provider when a session ends. `llm_extraction` defaults to `false`. When enabled, it sends redacted turn text for structured observation extraction. Set both to `false` for zero provider calls. Everything else on the write and recall path is deterministic. See [Security](Security) and [Configuration](Configuration).
