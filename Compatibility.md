# Compatibility

`local-memory` v1.5.0 uses SQLite schema v23. Migrations are transactional and additive: existing facts, sessions, vectors, observations, and fingerprint metadata are preserved. The full v18 to v23 chain has migration tests, and existing databases upgrade in place.

| Surface | Supported | Notes |
|---|---|---|
| Hermes Agent | `>=0.21.6` | `on_session_switch` was introduced in this release line |
| Hermes newer kwargs | `>=0.23.1` | `previous_message` and turn-author fields degrade gracefully on older hosts |
| Python | `3.10` to `3.13` | CI covers all four versions |
| Textual | `>=0.86,<9.0` | Tested against `0.86.3` and `8.2.8` |
| Rich | `>=13.7` | Used by the CLI renderer |
| SQLite | Python stdlib SQLite with FTS5 | No server, extension, or ORM |
| macOS | Apple Silicon and Intel | Local embedding device defaults to `mps` with CPU fallback |
| Linux | x86_64 and arm64 | CPU local embeddings |
| Embeddings | FTS5-only, OpenAI-compatible, local Hugging Face models | Optional; local Hugging Face needs the `local-embeddings` extra |
| Schema | v23 | v18 to v22 to v23 migration chain is tested |

## Hermes integration points

| Need | Surface used | Notes |
|---|---|---|
| LLM calls, including opt-in query rewrite | `ctx.llm` and `agent.plugin_llm.PluginLlm` | Query rewrite uses the `local_memory_query_rewrite` auxiliary task, with fallback to the active model if the host denies that route |
| Hermes base version | `hermes_cli.version_info.hermes_user_agent` | Public plugin API entry |
| Promote a fact into built-in `MEMORY.md` or `USER.md` | `tools.memory_tool` isolated in `core/promotion.py` | Lazily imported and documented for replacement once Hermes publishes a public writer |

## Hook behavior on older hosts

| Hook | Behavior when the host predates it |
|---|---|
| `on_session_switch` | Requires `>=0.21.6`, which the declared floor covers |
| `previous_message` | Read through `kwargs.get`; missing means no previous-turn hint |
| `agent_context` | Read through `kwargs.get`; missing is treated as `primary` |
| `platform` | `cron` and `subagent` drive typed `task:` and `agent:` write isolation; missing falls back to `agent_context` |
| `on_turn_start` author fields | Read through `kwargs.get`; missing means no author metadata |
| `on_session_delete` | Registered through `ctx.register_hook`; the host must support plugin hooks |

## CI

`.github/workflows/ci.yml` runs on Ubuntu for Python 3.10 to 3.13, plus one macOS 3.12 leg and a Textual `0.86.3` leg. It builds a wheel and sdist and installs the wheel in a clean virtual environment.

Full reference: [docs/COMPATIBILITY.md](https://github.com/zahidabdillahdev/local-memory/blob/main/docs/COMPATIBILITY.md).
