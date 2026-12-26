# Recipes

Copy-paste configurations for common setups. Every recipe uses the same SQLite file and schema v23. Switching modes keeps existing facts. Before a mode change, a backup is cheap:

```bash
hermes local-memory backup
```

## 1. Offline zero-download default

0 MB downloads, no API keys, fully offline. This is the recommended starting point.

```bash
hermes local-memory setup --embedding=fts-only --yes
hermes local-memory doctor --json
hermes local-memory status --json
```

Expected config values: `"semantic_recall": false`, `"embedding_provider": "none"`, `"embedding_preset": ""`. `doctor --json` reports `embedding:status` as FTS5/BM25 only with zero failures. Recall uses FTS5/BM25, temporal windows, graph links, and retrieval feedback.

To undo another recipe, run this one again. Facts stay where they are.

## 2. Local semantic search with Ollama

Ollama serves embeddings on `http://127.0.0.1:11434/v1` and needs no API key.

```bash
ollama serve
ollama pull nomic-embed-text

hermes local-memory setup --embedding=openai-compatible \
  --preset=ollama --model=nomic-embed-text --yes

hermes local-memory doctor --json
hermes local-memory status --json
```

`bge-m3` works the same way:

```bash
ollama pull bge-m3
hermes local-memory setup --embedding=openai-compatible \
  --preset=ollama --model=bge-m3 --yes
hermes local-memory reindex --force
```

If you change models later, rebuild vectors with `hermes local-memory reindex --force`.

## 3. BYOK OpenAI-compatible endpoint

The plugin resolves the key through Hermes's secret scope. Config stores the variable name only.

```bash
export OPENROUTER_API_KEY="..."
hermes local-memory setup --embedding=openai-compatible \
  --preset=openrouter --model=openai/text-embedding-3-small
hermes local-memory doctor --json
hermes local-memory reindex
```

Presets and suggested defaults:

| Preset | Suggested model | Key variable |
|---|---|---|
| `openrouter` | `openai/text-embedding-3-small` | `OPENROUTER_API_KEY` |
| `openai` | `text-embedding-3-small` | `OPENAI_API_KEY` |
| `gemini` | `gemini-embedding-001` | `GEMINI_API_KEY` |
| `voyage` | `voyage-3.5` | `VOYAGE_API_KEY` |
| `cohere` | `embed-v4.0` | `COHERE_API_KEY` |
| `jina` | `jina-embeddings-v3` | `JINA_API_KEY` |
| `mistral` | `mistral-embed` | `MISTRAL_API_KEY` |

Custom endpoint for vLLM, LM Studio, or any compatible server:

```bash
hermes local-memory setup --embedding=openai-compatible \
  --base-url=http://127.0.0.1:1234/v1 \
  --model=text-embedding-nomic-embed-text-v1.5 --yes
```

Never paste keys into `local_memory.json` or commit them. If a key is exposed, rotate it.

## 4. Subagent and cron isolation

Subagent (`agent:<name>`) and cron (`task:<id>`) sessions write only to their own scope and read Global, the parent project, and their own scope. Siblings do not see each other's data. The defaults are already safe:

```json
{
  "isolate_subagent_writes": true,
  "isolate_cron_writes": true
}
```

Inspect scopes and promote a verified finding:

```bash
hermes local-memory scopes --json
hermes local-memory trace "my query" --scope agent:researcher --json
hermes local-memory promote-scope 42 --to global --reason "verified useful"
hermes local-memory promote-scope 43 --to git:my-repo-1a2b3c4d --reason "project-wide"
```

Use the exact `scope_id` printed by `scopes --json` for `--to`. Promotion is recorded in `fact_history` and refuses to duplicate an identical active fact.

## 5. Git or dotfiles sync

JSONL export is deterministic and lossless. Re-importing the same file is idempotent: duplicates are skipped and conflicts stage into Pending by default.

```bash
hermes local-memory export --format jsonl --output ./dotfiles/local-memory.jsonl
ls -l ./dotfiles/local-memory.jsonl        # should be -rw------- (0600)
git -C ./dotfiles add local-memory.jsonl
git -C ./dotfiles commit -m "memory backup $(date -u +%Y-%m-%d)"

# On another machine
hermes local-memory import ./dotfiles/local-memory.jsonl --dry-run
hermes local-memory import ./dotfiles/local-memory.jsonl
hermes local-memory doctor --json
```

Useful variants:

```bash
hermes local-memory export --format jsonl --output ./dotfiles/memory-alpha.jsonl \
  --scope git:my-repo-1a2b3c4d --include-deleted --include-learnings
hermes local-memory export --format markdown --output ./dotfiles/local-memory.md
hermes local-memory import ./dotfiles/local-memory.jsonl --conflict-policy skip
```

`--conflict-policy` accepts `skip`, `stage`, or `overwrite`; the default is `stage`. Exports are `0600` and values are redacted at capture time. Never commit API keys or `.env` files.

## 6. Inspect and purge one archived session

`session` commands resolve the database from `HERMES_HOME` and `local_memory.json`. There is no `--db` flag, which avoids pointing at the wrong profile by accident.

```bash
hermes local-memory session list --json
hermes local-memory session show <session_id> --json

# Dry run: reports counts, deletes nothing
hermes local-memory session purge <session_id>
hermes local-memory session purge <session_id> --json

# Apply: removes events, chunks, summary, observations, scopes,
# learnings, watermarks, session jobs, embeddings, and FTS entries
hermes local-memory session purge <session_id> --yes

# Also remove durable facts sourced from this session
hermes local-memory session purge <session_id> --yes --include-facts
```

Durable facts stay unless `--include-facts` is passed. With that flag, related history, links, outcomes, embeddings, FTS rows, and retrieval feedback for those facts are removed too. `recall_metrics` rows remain because they hold only query hashes, lengths, timings, counts, and modes. Existing backups still contain the data; rotate or purge them separately. After a large purge, run `hermes local-memory compact`.

## 7. Run the recall evaluation baseline

Use a fresh temporary database, never the live profile.

```bash
python3 evals/recall_fixture.py --db ./local-memory-eval.db
python3 -m core.eval_recall --db ./local-memory-eval.db \
  --cases evals/recall_cases.json --warm-latency --json
```

The fixture stores no vectors. For a semantic run, embed its facts and summaries first with the same config passed to `--semantic`, then run:

```bash
python3 - <<'PY'
import json
from pathlib import Path
from core.embeddings import EmbeddingIndex, build_embedder
from core.store import MemoryStore

config = json.loads(Path("eval-config.json").read_text(encoding="utf-8"))
embedder = build_embedder(config)
if embedder is None or not embedder.is_available():
    raise SystemExit("embedding config is not available")
store = MemoryStore("local-memory-eval.db")
index = EmbeddingIndex(store.db_path, embedder)
try:
    print(index.backfill())
finally:
    index.close()
    store.close()
PY

python3 -m core.eval_recall --db ./local-memory-eval.db \
  --cases evals/recall_cases.json --semantic --config ./eval-config.json \
  --warm-latency --json
```

Full recipes with expected output and caveats: [docs/RECIPES.md](https://github.com/zahidabdillahdev/local-memory/blob/main/docs/RECIPES.md).
