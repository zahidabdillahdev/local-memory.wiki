# Schema

`local-memory` v1.5.0 uses SQLite schema v23. The database is a single file with WAL and `0600` permissions. Migrations are transactional and additive, and the v18 to v23 chain is covered by migration tests.

The diagram shows the core tables and a subset of their columns. Tables such as `meta`, `schema_migrations`, `jobs`, `recall_metrics`, `scopes`, `session_scopes`, `workspaces`, `consolidation_runs`, and `pipeline_runs` exist as well.

```mermaid
erDiagram
    SESSION_SUMMARIES ||--o{ EVENTS : "session_id"
    EVENTS ||--o{ OBSERVATIONS : "event_id"
    EVENTS ||--o{ FACTS : "source_event_id"
    FACTS ||--o{ FACT_LINKS : "source_fact_id"
    FACTS ||--o{ FACT_LINKS : "target_fact_id"
    FACTS ||--o| FACT_OUTCOMES : "fact_id"
    FACTS ||--o{ FACT_HISTORY : "fact_id"
    FACTS ||--o{ RETRIEVAL_FEEDBACK : "fact_id"
    FACTS ||--o{ EMBEDDINGS : "owner_id"

    SESSION_SUMMARIES {
        int id PK
        text session_id UK
        text title
        text summary
        int message_count
    }
    EVENTS {
        int id PK
        text session_id FK
        text turn_id
        text role
        text content_hash
        text scope_id
    }
    OBSERVATIONS {
        int id PK
        text session_id
        int event_id FK
        text text
        text type
        text status
        text valid_to
        int resolved_fact_id
    }
    FACTS {
        int id PK
        text text
        text category
        real importance
        real trust
        text valid_from
        text valid_to
        int superseded_by
        text trust_tier
    }
    FACT_LINKS {
        int id PK
        int source_fact_id FK
        int target_fact_id FK
        text relation
        real weight
        text valid_to
    }
    FACT_OUTCOMES {
        int fact_id PK
        text outcome_status
        text verified_by
    }
    FACT_HISTORY {
        int id PK
        int fact_id FK
        text action
        text new_text
    }
    RETRIEVAL_FEEDBACK {
        int id PK
        int fact_id FK
        text query
        text signal
    }
    EMBEDDINGS {
        text owner_type PK
        text owner_id PK
        text model PK
        int dim
        blob vector
    }
```

## Table notes

`events` stores redacted conversation turns. Each row belongs to a session, a turn, and a role, and carries a content hash for deduplication plus peer, workspace, and scope identifiers. `event_chunks` splits long events into searchable chunks and mirrors them into `event_chunks_fts`.

`facts` is the durable memory table. It carries the text, category, importance, confidence, trust, trust tier, temporal fields (`valid_from`, `valid_to`, `recorded_at`, `occurred_at`, `learned_at`), supersession pointers, and source event lineage. `facts_fts` is the FTS5 index.

`observations` holds candidate facts extracted from turns before they resolve. Status values include pending and candidate states, and rows can reference a target fact through `resolved_fact_id` or a conflict partner through `conflicts_with`. The nullable `valid_to` column preserves an extracted expiry through the review queue; approval and auto-accept carry it into the created fact, and `merge_pending_observation()` prefers the observation's `valid_to` with fallback to the target fact's.

`fact_history` is the audit trail for add, update, supersede, forget, restore, and evolution actions. `fact_links` stores typed edges between facts with relation, weight, confidence, validity window, and reinforcement counters. `fact_outcomes` records verified outcomes and evidence.

`embeddings` is keyed by `owner_type`, `owner_id`, and `model`, so facts and event chunks can share one table. `owner_id` is text and references different tables depending on `owner_type`, which is why the diagram relation to `facts` is conceptual.

`retrieval_feedback` stores helpful, unhelpful, harmful, and stale signals per fact. Queries are stored redacted and the table has no session id.

`session_summaries` holds the L1 summary and card for each session, mirrored into `session_summaries_fts`.

## Schema v23 change

Schema v23 adds a nullable `observations.valid_to TEXT` column. The migration is additive and idempotent: existing observation rows keep `NULL` and are not rewritten, and `schema_migrations` records version 23.

## Schema v22 change

Schema v22 narrowed two FTS update triggers to the columns they index. `facts_au` fires only on `UPDATE OF text, keywords, category`, and `event_chunks_au` fires only on `UPDATE OF content, role, session_id`. Recall counter bumps and embedding backfills no longer rewrite FTS rows. The migration drops and recreates triggers only; no table is rebuilt and no data is rewritten.
