# 04 — Database

## TL;DR

PostgreSQL is your database, your job queue, your pub/sub system, your search engine, and your vector store. Add Redis only when Postgres sweats. Add a dedicated vector DB only past 50M vectors.

---

## Phase: Solo

### PostgreSQL: The Everything Database

One database replaces five tools:

| Need | Typical tool | PostgreSQL equivalent |
|------|-------------|---------------------|
| Relational DB | MySQL, MariaDB | PostgreSQL (obviously) |
| Document store | MongoDB | JSONB columns |
| Full-text search | Elasticsearch | `tsvector` + `tsquery` + `GIN` index |
| Job queue | RabbitMQ, SQS | `SELECT ... FOR UPDATE SKIP LOCKED` |
| Vector search (AI) | Pinecone, Qdrant | `pgvector` extension |
| Pub/sub | Redis, NATS | `LISTEN` / `NOTIFY` |
| Time-series | InfluxDB | TimescaleDB extension |

### SKIP LOCKED as Job Queue

PostgreSQL has a built-in, ACID-compliant job queue. No RabbitMQ, no SQS, no external dependency.

```sql
-- Create a jobs table
CREATE TABLE jobs (
    id         BIGSERIAL PRIMARY KEY,
    queue      TEXT NOT NULL DEFAULT 'default',
    payload    JSONB NOT NULL,
    status     TEXT NOT NULL DEFAULT 'pending',
    attempts   INT DEFAULT 0,
    max_attempts INT DEFAULT 5,
    run_at     TIMESTAMPTZ DEFAULT NOW(),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    locked_at  TIMESTAMPTZ,
    finished_at TIMESTAMPTZ
);

CREATE INDEX idx_jobs_pending ON jobs (queue, run_at)
    WHERE status = 'pending';

-- Worker: grab one job atomically (no race conditions)
UPDATE jobs
SET status = 'processing', locked_at = NOW(), attempts = attempts + 1
WHERE id = (
    SELECT id FROM jobs
    WHERE queue = 'emails'
      AND status = 'pending'
      AND run_at <= NOW()
    ORDER BY run_at
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
RETURNING *;
```

`SKIP LOCKED` means multiple workers grab different jobs simultaneously without blocking each other. This handles hundreds of jobs per second on a single Postgres instance.

**When to switch to BullMQ/Redis:**
- You need >1,000 jobs/sec sustained throughput
- You need priority queues with complex scheduling
- You need real-time job progress tracking

### LISTEN/NOTIFY as Pub/Sub

PostgreSQL sends real-time notifications to connected clients. Zero external dependencies.

```sql
-- Publisher: send a notification
SELECT pg_notify('order_events', '{"order_id": 42, "status": "paid"}');

-- Or trigger-based (automatic on table changes)
CREATE OR REPLACE FUNCTION notify_change() RETURNS TRIGGER AS $$
BEGIN
    PERFORM pg_notify(
        TG_TABLE_NAME || '_changes',
        json_build_object(
            'op', TG_OP,
            'id', NEW.id
        )::text
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER orders_notify
    AFTER INSERT OR UPDATE ON orders
    FOR EACH ROW EXECUTE FUNCTION notify_change();
```

```typescript
// Consumer (Node.js)
import { Client } from 'pg';

const client = new Client(process.env.DATABASE_URL);
await client.connect();
await client.query('LISTEN order_events');

client.on('notification', (msg) => {
    const data = JSON.parse(msg.payload);
    console.log('Order event:', data);
    // Update dashboard, invalidate cache, trigger workflow
});
```

**Limitations:**
- Payload max 8KB (use it for signals, not data transfer)
- In-memory only — missed if no listener is connected
- Not a replacement for persistent message queues

**Use for:** real-time dashboard updates, cache invalidation, triggering background jobs.

### pgvector for AI

If you're building AI features, pgvector stores embeddings in the same database as your business data. No separate vector DB, no data sync, no extra infrastructure.

```sql
-- Enable the extension
CREATE EXTENSION vector;

-- Store embeddings alongside your data
ALTER TABLE documents ADD COLUMN embedding vector(1536);

-- Create an index for fast similarity search
CREATE INDEX ON documents
    USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);

-- Find similar documents
SELECT id, title, 1 - (embedding <=> $1) AS similarity
FROM documents
ORDER BY embedding <=> $1
LIMIT 10;
```

**Performance benchmarks (pgvector 0.8+, 2026):**
- 1M vectors: ~5ms query time with HNSW index
- 10M vectors: ~15ms query time
- 50M vectors: ~50ms query time (acceptable)

**When to switch to a dedicated vector DB (Qdrant, Weaviate):**
- >50M vectors with sub-10ms latency requirement
- Complex metadata filtering during vector search
- Multi-tenancy with per-tenant vector isolation
- You need hybrid search (vector + keyword + filters) at scale

### Docker Compose Setup

```yaml
services:
  db:
    image: pgvector/pgvector:pg17
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: myapp
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    command:
      - "postgres"
      - "-c" 
      - "shared_buffers=256MB"
      - "-c"
      - "work_mem=16MB"
      - "-c"
      - "maintenance_work_mem=128MB"
      - "-c"
      - "effective_cache_size=512MB"
      - "-c"
      - "max_connections=100"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myapp"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

Use `pgvector/pgvector:pg17` instead of plain `postgres:17` to get pgvector pre-installed.

---

## Phase: Small Team

### Backups (Non-Negotiable)

You need backups from day one. Two options:

**Option 1: pg_dump + cron (simplest)**

```bash
#!/bin/bash
# /opt/scripts/backup.sh
set -euo pipefail

BACKUP_DIR="/opt/backups/postgres"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=30

mkdir -p "$BACKUP_DIR"

docker compose exec -T db pg_dump -U myapp --format=custom myapp \
    | gzip > "$BACKUP_DIR/myapp_${TIMESTAMP}.sql.gz"

# Remove backups older than retention period
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +${RETENTION_DAYS} -delete

# Optional: upload to S3/B2
# aws s3 cp "$BACKUP_DIR/myapp_${TIMESTAMP}.sql.gz" s3://my-backups/postgres/
```

Cron: `0 3 * * * /opt/scripts/backup.sh`

**Option 2: pgBackRest (production-grade)**

pgBackRest gives you incremental backups, point-in-time recovery (PITR), and parallel backup/restore. Worth the setup when your database exceeds 10GB.

```ini
# /etc/pgbackrest/pgbackrest.conf
[myapp]
pg1-path=/var/lib/postgresql/data

[global]
repo1-type=s3
repo1-s3-bucket=my-backups
repo1-s3-region=eu-central-1
repo1-s3-endpoint=s3.eu-central-1.amazonaws.com
repo1-retention-full=4
repo1-retention-diff=14
compress-type=zst
process-max=2
```

```bash
# Full backup (weekly)
pgbackrest --stanza=myapp --type=full backup

# Incremental backup (daily)
pgbackrest --stanza=myapp --type=incr backup

# Restore to a point in time
pgbackrest --stanza=myapp --type=time \
    --target="2026-04-06 14:30:00" restore
```

### Connection Pooling

When multiple application instances connect to Postgres, use PgBouncer:

```yaml
services:
  pgbouncer:
    image: edoburu/pgbouncer:latest
    environment:
      DATABASE_URL: postgres://myapp:${DB_PASSWORD}@db:5432/myapp
      POOL_MODE: transaction
      MAX_CLIENT_CONN: 200
      DEFAULT_POOL_SIZE: 20
    ports:
      - "6432:6432"
    depends_on:
      - db
```

Applications connect to PgBouncer (port 6432) instead of Postgres directly. PgBouncer multiplexes 200 app connections into 20 database connections.

**When to add PgBouncer:**
- More than 50 concurrent database connections
- Serverless functions (each invocation opens a connection)
- Multiple application instances sharing one database

### Useful Extensions

```sql
-- Enable useful extensions on a new database
CREATE EXTENSION IF NOT EXISTS vector;          -- AI embeddings
CREATE EXTENSION IF NOT EXISTS pg_trgm;         -- Fuzzy text search
CREATE EXTENSION IF NOT EXISTS uuid_ossp;       -- UUID generation (or use gen_random_uuid())
CREATE EXTENSION IF NOT EXISTS pg_stat_statements; -- Query performance tracking
```

`pg_stat_statements` is the most underused tool. It tracks every query's execution time, helping you find slow queries before users complain:

```sql
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

---

## Phase: Growth

### Read Replicas

When reads dominate (dashboards, reports, analytics), add a streaming replica:

```
┌───────────────┐         ┌───────────────┐
│ Primary       │────────→│ Replica       │
│ (writes)      │  WAL    │ (reads)       │
│               │ stream  │               │
└───────────────┘         └───────────────┘
     ↑                         ↑
   App writes               App reads
   API mutations             Dashboards
                             Reports
                             Analytics
```

**When to add a replica:**
- Queries compete for CPU/IO with writes
- Reporting queries slow down the API
- You need a hot standby for failover

### When to Add Redis

| Symptom | Try first (PostgreSQL) | Then add Redis |
|---------|----------------------|----------------|
| Slow repeated queries | Materialized views | Redis cache |
| Session storage | `pg_session` | Redis sessions |
| Rate limiting | Counter table | Redis `INCR` + `EXPIRE` |
| Leaderboards | Window functions | Redis sorted sets |
| >1,000 jobs/sec | `SKIP LOCKED` is enough | BullMQ on Redis |

Redis is a tool you add when PostgreSQL is measurably insufficient — not because a blog post recommended it.

**Redis Docker Compose:**

```yaml
services:
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### PostgreSQL Tuning for Growth

Adjust these settings based on your VPS RAM (example for 8GB):

| Setting | Default | 8GB RAM server | What it does |
|---------|---------|---------------|-------------|
| `shared_buffers` | 128MB | 2GB (25% RAM) | In-memory cache for data |
| `effective_cache_size` | 4GB | 6GB (75% RAM) | Planner hint for OS cache |
| `work_mem` | 4MB | 32MB | Per-query sort/hash memory |
| `maintenance_work_mem` | 64MB | 512MB | VACUUM, CREATE INDEX |
| `max_connections` | 100 | 100 (use PgBouncer) | Keep this low |
| `wal_buffers` | -1 (auto) | 64MB | WAL write buffer |
| `random_page_cost` | 4.0 | 1.1 (SSD) | Planner hint for SSD |

Use [PGTune](https://pgtune.leopard.in.ua/) to generate tuning configs for your hardware.

---

## Decision Matrix

```
Q: Do I need a database?
  Yes → PostgreSQL. Always PostgreSQL.

Q: Do I need document storage?
  Use JSONB columns in PostgreSQL.

Q: Do I need full-text search?
  <1M documents → PostgreSQL tsvector + GIN index
  >1M documents with complex queries → Consider Elasticsearch

Q: Do I need vector search (AI)?
  <50M vectors → pgvector
  >50M vectors with <10ms latency → Qdrant or Weaviate

Q: Do I need a job queue?
  <1,000 jobs/sec → PostgreSQL SKIP LOCKED
  >1,000 jobs/sec → BullMQ on Redis

Q: Do I need real-time notifications?
  <8KB payloads → PostgreSQL LISTEN/NOTIFY
  Persistent pub/sub → Redis Streams

Q: Do I need caching?
  Try materialized views first → Then Redis
```

---

## Sources

- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/17/)
- [pgvector — Open-source vector similarity search](https://github.com/pgvector/pgvector)
- [The Unreasonable Effectiveness of SKIP LOCKED](https://www.inferable.ai/blog/posts/postgres-skip-locked)
- [PostgreSQL LISTEN/NOTIFY](https://www.postgresql.org/docs/current/sql-listen.html)
- [pgBackRest Documentation](https://pgbackrest.org/)
- [PGTune — PostgreSQL Configuration Generator](https://pgtune.leopard.in.ua/)
- [PgBouncer Documentation](https://www.pgbouncer.org/)
- [pg_stat_statements — Track Query Performance](https://www.postgresql.org/docs/current/pgstatstatements.html)
