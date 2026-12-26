# local-memory wiki

`local-memory` is a local-first persistent memory provider for [Hermes Agent](https://github.com/NousResearch/hermes-agent). It keeps durable facts, redacted conversation turns, session summaries, optional embeddings, graph links, and retrieval feedback in one SQLite file. Recall runs deterministically without an LLM call, and the CLI and TUI expose what was stored, recalled, and skipped.

Version 1.5.0 adds observation expiry preservation, settings surface parity, review and recall fixes, and a cleaner module layout.

## Documentation

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Components, data flow, scopes, and the fact lifecycle |
| [Retrieval pipeline](Retrieval-Pipeline) | How a prompt becomes injected context, evidence tiers, and tuning |
| [Configuration](Configuration) | Config keys, embedding modes, extraction, retention, and backups |
| [Recipes](Recipes) | Copy-paste setups for offline, Ollama, BYOK, isolation, sync, and purge |
| [Schema](Schema) | Core tables and relationships in SQLite schema v23 |
| [Compatibility](Compatibility) | Supported Hermes, Python, SQLite, and platform versions |
| [Security](Security) | Threat model, privacy behavior, and trust boundaries |
| [FAQ](FAQ) | Short answers to common questions |
| [Version history](Version-History) | Releases from v1.0.0 to v1.5.0 |

## Quick start

```bash
hermes plugins install https://github.com/zahidabdillahdev/local-memory
hermes local-memory setup --embedding=fts-only --yes
hermes local-memory doctor --json
```

`doctor --json` should report `status: ok` with zero failures. A missing first-run database is a warning, not a failure.

## Where the data lives

- Database: `$HERMES_HOME/local_memory.db` (usually `~/.hermes/local_memory.db`), SQLite with WAL and `0600` permissions.
- Config: `$HERMES_HOME/local_memory.json`, also `0600`. It stores variable names for credentials, never the values.
- Backups: `$HERMES_HOME/backups/local-memory/`, with SHA-256 sidecars and `0700` directory permissions.
- Optional embeddings and optional LLM calls are the only paths that can leave the machine. Both are covered in [Security](Security).

## Overview

```mermaid
flowchart LR
    A[Hermes Agent]:::entry --> B[local-memory provider]:::core
    B --> C[(local_memory.db<br/>WAL · 0600 · schema v23)]:::core
    B -. optional .-> E[Embedding endpoint]:::opt
    B -. opt-in cold path .-> L[Hermes model provider]:::opt

    classDef entry fill:#fabd2f,stroke:#282828,color:#282828,font-weight:bold
    classDef core fill:#282828,stroke:#fabd2f,color:#fabd2f,stroke-width:2px
    classDef opt fill:#282828,stroke:#d3869b,color:#d3869b,stroke-width:2px
    linkStyle default stroke:#a89984,stroke-width:2px
```

## Project links

- Repository: https://github.com/zahidabdillahdev/local-memory
- README: https://github.com/zahidabdillahdev/local-memory#readme
- Agent onboarding: https://github.com/zahidabdillahdev/local-memory/blob/main/llms.txt
- Changelog: https://github.com/zahidabdillahdev/local-memory/blob/main/CHANGELOG.md
- Contributing: https://github.com/zahidabdillahdev/local-memory/blob/main/CONTRIBUTING.md
