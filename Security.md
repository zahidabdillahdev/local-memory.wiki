# Security

`local-memory` is a single-user, local-first store. It runs no server, creates no account, and sends no telemetry. The database stays on disk unless you configure an embedding endpoint, enable an LLM-backed cold-path feature, or export data yourself.

```mermaid
flowchart LR
    L[local-memory provider]:::core
    subgraph local["Stays on the machine"]
        DB[(local_memory.db<br/>WAL · 0600)]:::core
        CFG[local_memory.json<br/>variable names only]:::read
        BK[Backups<br/>SHA-256 sidecars · 0700 dir]:::read
    end
    L --> DB
    L --> CFG
    L --> BK
    L -. redacted text only, when configured .-> E[Embedding endpoint]:::opt
    L -. redacted transcript, session_summary_llm true .-> M[Hermes model provider]:::opt

    classDef core fill:#282828,stroke:#fabd2f,color:#fabd2f,stroke-width:2px
    classDef read fill:#3c3836,stroke:#83a598,color:#ebdbb2,stroke-width:2px
    classDef opt fill:#282828,stroke:#d3869b,color:#d3869b,stroke-width:2px
    linkStyle default stroke:#a89984,stroke-width:2px
```

## Assets

| Asset | Location | Sensitivity |
|---|---|---|
| Facts and sessions | `$HERMES_HOME/local_memory.db` | Preferences, decisions, conversation history |
| WAL and SHM sidecars | Beside the database | Same content while writes are in flight |
| Configuration | `$HERMES_HOME/local_memory.json` | Paths, scopes, model names; no raw secrets |
| Backups | `$HERMES_HOME/backups/local-memory/` | Full snapshots and SHA-256 sidecars |
| Credentials | Hermes profile secret scope | Read through `agent.secret_scope.get_secret`; never serialized |

## Main controls

- Database, WAL, SHM, and journal files use `0600`. Backup directories use `0700`.
- Backups carry SHA-256 sidecars in `sha256sum` format. Verification never rewrites a backup. Restore validates before copying, uses `trusted_schema=OFF` when inspecting, and rejects views, unknown triggers, and non-FTS5 virtual tables.
- `PRAGMA secure_delete=ON` clears freed pages. Hard purge removes facts, history, links, outcomes, and vectors. WAL checkpoint and truncate are covered by regression tests.
- Secrets are redacted deterministically before storage and again before embedding. Key values never reach `doctor --json`, logs, or error messages. URL userinfo is stripped, and cross-origin or HTTPS-downgrade redirects are refused.
- Scoped sessions are clamped on every read, including default reads, explicit `scope_id`, and `all_scopes`. Writes, updates, forgets, approvals, rejections, duplicate reinforcement, and session purge stay inside the session's own scope and owner boundary.
- Pinned facts raise `PinnedFactError`, which maps to `FACT_PINNED` for tools. Unpinned data can still be removed by `local_memory_forget` with `hard` or `purge_source`, so review tool exposure and backups if a prompt-injected model is a concern.
- Prefetch output starts with an untrusted-data header, and search, list, and session JSON results carry the same notice. Suspicious text is tagged rather than removed.
- Jobs use leases, heartbeats, stale-job recovery, and dead-letter handling.

## What can leave the machine

Embedding calls are opt-in. With `fts-only`, `huggingface`, `ollama`, or `lmstudio`, no embedding API call is made. With `openai_compatible`, only redacted text goes to the endpoint you configure.

`session_summary_llm` defaults to `true`. When a session ends, a redacted, capped transcript is sent to the configured Hermes model provider. `llm_extraction` defaults to `false`. When enabled, redacted turn text is sent for structured observation extraction. Set both flags to `false` for zero model provider calls.

Telemetry is off in every mode. There is no analytics, remote config, account system, or background upload.

## Residual risk

- There is no at-rest encryption layer. The database relies on filesystem permissions and OS full-disk encryption such as FileVault or LUKS. A user with the same OS account can read it.
- Backups are copies. Deleting a live fact does not delete older backups. Rotate or purge them separately.
- Remote embeddings and LLM features are trust boundaries you opt into. They see redacted text, but they still see text.
- Event retention is unbounded by default. `event_retention_days` and `max_events` both default to `0`. Recommended starting values are `90` days and `50000` events.
- OS snapshots and swap may retain deleted content outside the plugin's control. `secure_delete` only covers SQLite pages.
- Prompt-injection heuristics are not a sandbox. Stored text is labeled and regex-tagged, but paraphrased or non-English injection patterns can bypass the tagger. Treat agent-extracted facts as untrusted data.

## Verification

```bash
hermes local-memory doctor --json
hermes local-memory backup --verify latest
hermes local-memory quality --json
```

`doctor --json` reports embedding readiness, file permissions, backup checksum status, schema state, orphaned rows, active optional LLM flags, and event-retention advisories. The test suite covers file modes, raw-byte purge, secret redaction, scope boundaries, scoped legacy handlers, backup schema checks, operator feedback scoping, purge ownership, and pinned-rule errors.

Full documents: [SECURITY.md](https://github.com/zahidabdillahdev/local-memory/blob/main/SECURITY.md) and [docs/THREAT_MODEL.md](https://github.com/zahidabdillahdev/local-memory/blob/main/docs/THREAT_MODEL.md).
