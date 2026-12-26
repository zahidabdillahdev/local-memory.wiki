# FAQ

## Does local-memory send my memory anywhere?

No telemetry, no analytics, and no background upload. Two optional features can call an external endpoint. With `openai_compatible` embeddings, redacted text goes to the endpoint you configure. With `session_summary_llm` (default `true`), a redacted, capped transcript goes to the configured Hermes model provider when a session ends. Set `session_summary_llm: false` and leave `llm_extraction: false` for zero provider calls. See [Security](Security).

## Do I need an embedding model or an API key?

No. The default mode is `fts-only`: FTS5/BM25 with temporal windows, graph links, and retrieval feedback, with no download and no key. Ollama adds local semantic recall without a key. BYOK endpoints and local Hugging Face models are optional.

## Where is my database, and how do I back it up?

The database is `$HERMES_HOME/local_memory.db`, usually `~/.hermes/local_memory.db`, with WAL and `0600` permissions. Run:

```bash
hermes local-memory backup
hermes local-memory backup --verify latest
hermes local-memory backup --list
```

Backups live in `$HERMES_HOME/backups/local-memory/` with SHA-256 sidecars and a `0700` directory. `backup --restore latest` prints a plan without writing. Add `--yes` with `--to` or `--replace` to write; close Hermes first, because restore refuses while the database file is held.

## How do I switch embedding modes without losing facts?

Use `hermes local-memory setup --embedding=...` with the preset you want. Facts, history, and links stay in place; only future writes use the new backend. When the model or dimensions change, rebuild vectors with `hermes local-memory reindex --force`. Facts are untouched. See [Recipes](Recipes).

## How do subagents and cron tasks keep their memory separate?

By default, subagents write to `agent:<name>` and cron tasks write to `task:<id>`. They read Global, the parent project, and their own scope. Siblings never see each other's writes. `hermes local-memory scopes --json` lists scopes, and `hermes local-memory promote-scope <fact-id> --to global --reason "..."` promotes a verified finding with an audit record.

## How can I see exactly what will be injected on the next turn?

```bash
hermes local-memory preview "my query" --json
hermes local-memory preview "my query" --raw
hermes local-memory trace "my query" --json
```

`preview` shows the block, section budgets, exclusions, and omissions. `trace` shows per-channel scores, gate decisions, and fallback status. The TUI tab `7 Context Preview` renders the same block with budget bars. An empty query previews the baseline profile and pinned rules.

## What are `evidence_tier` and `abstention_reason`?

`evidence_tier` tells you how much confidence the recall step has in the returned context: `supported`, `related`, `none`, or `unjudged`. When it is `none`, `abstention_reason` says why nothing was injected: `no_candidates`, `gate_dropped`, `relative_margin`, or `evidence_floor`. `top_signal` is a heuristic ranking signal, not a calibrated probability. The fields are described in [Retrieval pipeline](Retrieval-Pipeline).

## Why did a search return nothing useful even though a fact exists?

Run `hermes local-memory trace "<query>" --json` and check the gate decisions. Common causes are scope filters, trust or feedback floors, a query that matches no indexed terms, or the signal gate dropping weak candidates. Broadening the wording or checking `scopes --json` often explains it. `quality --json` shows empty, gate-drop, and fallback rates over time.

## How do I delete one session or one fact?

For a session, inspect first:

```bash
hermes local-memory session list
hermes local-memory session show <session_id>
hermes local-memory session purge <session_id>          # dry run
hermes local-memory session purge <session_id> --yes    # apply
```

Durable facts are kept unless you add `--include-facts`. For a single fact, use `hermes local-memory forget <fact_id>`. Pinned facts cannot be removed by tools; unpin them first if you really mean to. Hard delete is irreversible, and older backups still contain the data.

## Does local-memory replace the built-in MEMORY.md and USER.md?

No. Both can coexist. `local-memory` stores facts, redacted turns, session summaries, observations, links, embeddings, and retrieval feedback in its own database. `skip_builtin_mirrors` defaults to `true` so recall avoids duplicating entries already present in `MEMORY.md` or `USER.md`. Promotion into the built-in files exists as a documented bridge in `core/promotion.py`.

## Does it need a server, daemon, or external database?

No. The provider runs inside Hermes, and the database is a single SQLite file with WAL. Background jobs run on an in-process job worker started by the provider. Retrieval does not call an LLM. Optional embeddings are HTTP calls only when you configure a remote endpoint.

## What should I run first when something looks wrong?

```bash
hermes local-memory doctor --json
hermes local-memory status --json
hermes local-memory health --json
```

`doctor --json` covers runtime, release metadata, foreign keys, embedding readiness, permissions, backups, schema state, and orphaned rows. A fresh install with no database yet reports a warning, not a failure. For schema mismatches, update the plugin instead of editing SQLite. For a failed `quick_check`, stop the gateway, back up, and inspect before writing anything.

## Why is the config file 0600, and where do secrets live?

`local_memory.json` stores the names of credential variables, such as `OPENROUTER_API_KEY`, and never the values. Hermes resolves the value through its profile secret scope, and the plugin reads it with `agent.secret_scope.get_secret`. Keep the config at `0600` and never commit it or an export with `.env` values.

## Which versions does it support?

Hermes Agent `>=0.21.6`, Python `3.10` to `3.13`, SQLite with FTS5 from the standard library, and schema v23. See [Compatibility](Compatibility).
