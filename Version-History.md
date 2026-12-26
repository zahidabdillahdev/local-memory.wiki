# Version history

Releases from the first public debut to v1.5.0. Dates come from the changelog.

```mermaid
timeline
    title local-memory releases
    section December 2026
        Dec 7 : v1.0.0 first public release : v1.0.1 fresh-install polish : v1.0.2 maintenance CLI : v1.0.3 evidence tiers
        Dec 8 : v1.0.4 live context preview
        Dec 9 : v1.0.5 CLI and TUI polish : v1.1.0 Review Center and verified restore
        Dec 11 : v1.2.0 schema v22 and performance
        Dec 16 : v1.3.0 evolution coverage and observability
        Dec 20 : v1.4.0 evidence-aware recall and evaluation
        Dec 26 : v1.5.0 schema v23 and settings parity
```

| Version | Date | Highlights |
|---|---|---|
| v1.0.0 | 2026-12-07 | First public MIT release. SQLite store for facts, redacted turns, summaries, and optional embeddings. Deterministic hybrid recall with FTS5, vectors, graph links, temporal windows, and feedback. Scopes, conflict handling, portability, CLI and TUI basics. |
| v1.0.1 | 2026-12-07 | Fresh install with zero failures in FTS5 mode. Agent-first onboarding in `llms.txt`. Visual proof assets, packaging, and memory fixes. |
| v1.0.2 | 2026-12-07 | `stats` and `compact` commands, maintenance tooling, security and resilience hardening, lighter imports, compatibility notes. |
| v1.0.3 | 2026-12-07 | Additive recall metadata: `evidence_tier`, `abstention_reason`, `candidate_count`, `top_signal`. `stats.health` invariants. CLI, TUI, and SQLite reliability work. |
| v1.0.4 | 2026-12-08 | Recall safety and profile quality: active facts win over retired duplicates, historical query fixes. Live context preview and plugin ergonomics. |
| v1.0.5 | 2026-12-09 | CLI theming and help layout, TUI polish, time-bound fact handling, dependency cleanup. |
| v1.1.0 | 2026-12-09 | Read-only Review Center queue and seventh TUI tab. Verified restore with safety backups. Conflict review and portability improvements. Schema stays v21. |
| v1.2.0 | 2026-12-11 | Schema v22 narrows FTS triggers to indexed columns. Hot-path performance work, local embedding updates, Review Center refinements. |
| v1.3.0 | 2026-12-16 | Post-write evolution queued from every fact-create and supersede path, with read-only observability in `stats`, `health`, and the TUI. Review detail metadata and Health evolution section. Schema stays v22. |
| v1.4.0 | 2026-12-20 | Evidence-aware recall diagnostics and token budget, temporal intent and supersession lineage, opt-in query-profile weights, recall evaluation harness, faster local vector search, and refreshed English and Chinese documentation. Schema stays v22. |
| v1.5.0 | 2026-12-26 | Schema v23 adds `observations.valid_to` so extracted expiry times survive review and approval. Settings surface parity, CLI and tool error fixes, recall and prefetch fixes, shared path helper, `MemoryStore` and provider module splits, and refreshed English and Chinese documentation. |

## Where to read more

- Full entries: [CHANGELOG.md](https://github.com/zahidabdillahdev/local-memory/blob/main/CHANGELOG.md)
- Release builds and tags: [GitHub releases](https://github.com/zahidabdillahdev/local-memory/releases)
