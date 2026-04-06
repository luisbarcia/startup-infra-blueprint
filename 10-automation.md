# 10 — Automation

## TL;DR

n8n is the default for workflow automation. Use queue mode in production. BullMQ for background jobs. PostgreSQL LISTEN/NOTIFY for real-time signals. Don't touch Kafka until you hit 100k events/sec.

---

## Phase: Solo

### n8n: The Default Workflow Engine

n8n is the self-hosted Zapier. Visual workflow builder, 400+ integrations, code nodes for custom logic. One Docker container to start.

```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    environment:
      DB_TYPE: postgresdb
      DB_POSTGRESDB_HOST: db
      DB_POSTGRESDB_PORT: 5432
      DB_POSTGRESDB_DATABASE: n8n
      DB_POSTGRESDB_USER: n8n
      DB_POSTGRESDB_PASSWORD: ${N8N_DB_PASSWORD}
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY}
      WEBHOOK_URL: https://n8n.example.com
      N8N_PROTOCOL: https
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      db:
        condition: service_healthy
```

**Critical:** Back up `N8N_ENCRYPTION_KEY`. If lost, all stored credentials become permanently unusable. Store it in your password manager and in your secrets management system.

**When to use n8n:**
- Multi-step workflows across SaaS tools (Stripe -> Slack -> Email -> CRM)
- Non-technical team members need to create/edit workflows
- Webhook processing with branching logic
- Scheduled tasks (daily reports, data sync)

**When NOT to use n8n:**
- Simple cron jobs (use system cron or node-cron)
- High-throughput background jobs (>100/sec) — use BullMQ
- Complex state machines — use Temporal

### PostgreSQL LISTEN/NOTIFY for Events

Before adding Redis, Kafka, or any message broker — try PostgreSQL. You already have it.

```sql
-- Trigger on table changes
CREATE OR REPLACE FUNCTION notify_change() RETURNS TRIGGER AS $$
BEGIN
    PERFORM pg_notify(
        TG_TABLE_NAME || '_changes',
        json_build_object(
            'op', TG_OP,
            'id', NEW.id,
            'timestamp', NOW()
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
// Listen for order changes in your app
import { Client } from 'pg';

const listener = new Client(process.env.DATABASE_URL);
await listener.connect();
await listener.query('LISTEN orders_changes');

listener.on('notification', (msg) => {
    const event = JSON.parse(msg.payload!);
    if (event.op === 'INSERT') {
        // Update dashboard, send notification, trigger workflow
        console.log('New order:', event.id);
    }
});
```

**Characteristics:**
- Zero external dependencies
- Sub-millisecond latency
- Payload limit: 8KB (use for signals, not bulk data)
- In-memory only — missed if no listener is connected
- Not a persistent queue — use SKIP LOCKED for that

**Use for:** real-time dashboard updates, cache invalidation, triggering background processing.

### BullMQ for Background Jobs

For anything that needs retries, scheduling, or processing outside the request cycle.

```typescript
import { Queue, Worker } from 'bullmq';
import IORedis from 'ioredis';

const redis = new IORedis(process.env.REDIS_URL);

// Define queues
const emailQueue = new Queue('emails', { connection: redis });
const reportQueue = new Queue('reports', { connection: redis });

// Add a job
await emailQueue.add(
    'welcome-email',
    { userId: 123, email: 'user@example.com' },
    {
        attempts: 5,
        backoff: { type: 'exponential', delay: 2000 },
        removeOnComplete: { age: 3600 },     // Cleanup after 1 hour
        removeOnFail: { age: 7 * 86400 },    // Keep failures for 7 days
    }
);

// Process jobs
const emailWorker = new Worker('emails', async (job) => {
    await sendEmail(job.data.email, job.data.userId);
}, {
    connection: redis,
    concurrency: 5,
});

emailWorker.on('failed', (job, err) => {
    console.error(`Email job ${job?.id} failed: ${err.message}`);
});
```

**BullMQ vs PostgreSQL SKIP LOCKED:**

| Feature | PostgreSQL SKIP LOCKED | BullMQ (Redis) |
|---------|----------------------|----------------|
| External dependency | None | Redis |
| Throughput | ~500 jobs/sec | ~10,000 jobs/sec |
| Priority queues | Manual | Built-in |
| Scheduled jobs | Manual (run_at column) | Built-in (delay, cron) |
| Job progress | Manual | Built-in |
| Dashboard UI | None | Bull Board |
| Best for | Simple queues, MVP | Production workloads |

**Rule:** Start with SKIP LOCKED. Move to BullMQ when you need retries, scheduling, or >500 jobs/sec.

---

## Phase: Small Team

### n8n Queue Mode

When single-instance n8n can't keep up (>100 concurrent workflow executions), switch to queue mode:

```
┌──────────────────────────┐
│  n8n Main (UI, webhooks) │
└──────────┬───────────────┘
           │ Redis Queue
     ┌─────┼─────┐
     ▼     ▼     ▼
┌────────┐ ┌────────┐ ┌────────┐
│Worker 1│ │Worker 2│ │Worker 3│
└────────┘ └────────┘ └────────┘
```

```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    environment:
      EXECUTIONS_MODE: queue
      QUEUE_BULL_REDIS_HOST: redis
      QUEUE_BULL_REDIS_PORT: 6379
      N8N_METRICS: 'true'          # Prometheus metrics
      # ... (other env vars)
    ports:
      - "5678:5678"

  n8n-worker:
    image: n8nio/n8n:latest
    command: worker
    environment:
      EXECUTIONS_MODE: queue
      QUEUE_BULL_REDIS_HOST: redis
      QUEUE_BULL_REDIS_PORT: 6379
      N8N_ENCRYPTION_KEY: ${N8N_ENCRYPTION_KEY}  # Must match main
      # ... (same DB config as main)
    deploy:
      replicas: 2

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
```

**Scaling rules:**
- 1 worker per CPU core available
- Each worker: 1-2 CPU cores, 2-4 GB RAM
- Monitor queue depth via Prometheus — add workers when queue grows

### n8n Prometheus Metrics

Enable metrics and scrape them:

```yaml
# n8n environment
N8N_METRICS: 'true'
```

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'n8n'
    static_configs:
      - targets: ['n8n:5678']
    metrics_path: '/metrics'
```

**Key metrics to monitor:**
- Workflow execution count (success/failure)
- Execution duration (p50, p95)
- Queue depth (pending jobs)
- Worker utilization

### Webhook Reliability

Webhooks fail. Networks fail. Servers restart. Build reliability from the start.

**Pattern: Queue-first webhook processing**

```typescript
// Never process webhooks synchronously
app.post('/webhooks/stripe', express.raw({ type: 'application/json' }), async (req, res) => {
    // 1. Validate signature
    const event = stripe.webhooks.constructEvent(
        req.body,
        req.headers['stripe-signature']!,
        process.env.STRIPE_WEBHOOK_SECRET!
    );

    // 2. Enqueue immediately (don't process here)
    await webhookQueue.add('stripe', {
        type: event.type,
        data: event.data,
        eventId: event.id,
    }, {
        jobId: event.id,  // Idempotency — same event ID = same job
        attempts: 10,
        backoff: { type: 'exponential', delay: 1000 },
    });

    // 3. Return 200 instantly
    res.json({ received: true });
});
```

**Exponential backoff with jitter:**

```
Attempt 1:  1s  + jitter
Attempt 2:  2s  + jitter
Attempt 3:  4s  + jitter
Attempt 4:  8s  + jitter
Attempt 5:  16s + jitter
Attempt 6:  32s + jitter
Attempt 7+: 1h  + jitter (capped)
```

Jitter prevents thundering herd — if 1,000 webhooks fail at the same time, they don't all retry in lockstep.

**Dead Letter Queue (DLQ):**

After exhausting retries, move failed jobs to a DLQ for manual review:

```typescript
const webhookWorker = new Worker('webhooks', processWebhook, {
    connection: redis,
});

webhookWorker.on('failed', async (job, err) => {
    if (job && job.attemptsMade >= 10) {
        // Move to DLQ
        await dlqQueue.add('failed-webhook', {
            originalData: job.data,
            error: err.message,
            failedAt: new Date().toISOString(),
            attempts: job.attemptsMade,
        });
        // Alert ops
        await notify('Webhook permanently failed: ' + job.data.eventId);
    }
});
```

---

## Phase: Growth

### Event-Driven Architecture

At growth phase, combine all three patterns:

```
┌─────────────────────────────────────────────┐
│               PostgreSQL                     │
│  ┌─────────────────────────────────┐        │
│  │ LISTEN/NOTIFY (real-time)       │        │
│  │ → Dashboard updates             │        │
│  │ → Cache invalidation            │        │
│  └─────────────────────────────────┘        │
│  ┌─────────────────────────────────┐        │
│  │ SKIP LOCKED (simple jobs)       │        │
│  │ → Audit log writes              │        │
│  │ → Data cleanup tasks            │        │
│  └─────────────────────────────────┘        │
└─────────────────────────────────────────────┘
                    +
┌─────────────────────────────────────────────┐
│               Redis + BullMQ                 │
│  → Email delivery                            │
│  → Webhook processing                        │
│  → Report generation                         │
│  → Scheduled tasks (cron-like)               │
└─────────────────────────────────────────────┘
                    +
┌─────────────────────────────────────────────┐
│               n8n (queue mode)               │
│  → Complex multi-step workflows              │
│  → Third-party integrations                  │
│  → Non-technical user workflows              │
└─────────────────────────────────────────────┘
```

### When to Consider Temporal

Temporal handles long-running, stateful workflows that survive process restarts. It's powerful but complex.

**Use Temporal when:**
- Workflows run for hours/days (order fulfillment, approval chains)
- You need guaranteed exactly-once execution
- Complex compensation logic (saga pattern)
- You can dedicate someone to operate it

**Don't use Temporal when:**
- Simple background jobs → BullMQ
- Visual workflow builder → n8n
- You don't have dedicated ops → stick with simpler tools

### When to Consider Inngest

Inngest provides durable functions as a service — simpler than Temporal, more powerful than BullMQ.

```typescript
import { inngest } from './client';

export const processOrder = inngest.createFunction(
    { id: 'process-order', retries: 5 },
    { event: 'order/created' },
    async ({ event, step }) => {
        // Each step is durable — survives restarts
        const payment = await step.run('charge-payment', async () => {
            return await stripe.charges.create({ ... });
        });

        await step.run('send-confirmation', async () => {
            await sendEmail(event.data.email, payment);
        });

        // Wait for external event (up to 7 days)
        const shipment = await step.waitForEvent('shipment/ready', {
            timeout: '7d',
        });

        await step.run('notify-shipped', async () => {
            await sendEmail(event.data.email, shipment);
        });
    }
);
```

**Trade-off:** Inngest is cloud-only (not self-hostable). If self-hosting is a requirement, use BullMQ + n8n or Temporal.

### Event Streaming (When You Actually Need It)

| Technology | Throughput | Complexity | Startup fit |
|-----------|-----------|-----------|------------|
| PG LISTEN/NOTIFY | Low (signals) | Very low | Excellent |
| Redis Streams | 1,000s/sec | Low | Very good |
| NATS | 100k+/sec | Low | Good |
| Kafka | Millions/sec | High | Poor |

**Kafka is for:**
- >100k events/sec sustained
- Multi-team event streaming with replay
- Event sourcing with immutable audit trail
- You have a dedicated person who knows Kafka

**Everyone else:** Redis Streams covers 99% of startup event streaming needs.

---

## Decision Matrix

```
Q: I need to send an email after a user signs up
  → BullMQ job (or PG SKIP LOCKED for MVP)

Q: I need to sync data between Stripe, my DB, and Slack
  → n8n workflow

Q: I need real-time dashboard updates
  → PostgreSQL LISTEN/NOTIFY + WebSocket

Q: I need reliable webhook delivery with retries
  → BullMQ with exponential backoff + DLQ

Q: I need a workflow that runs for days
  → Temporal (self-hosted) or Inngest (cloud)

Q: I need to process 50,000 events/sec
  → Redis Streams or NATS

Q: I need to process 500,000 events/sec
  → Kafka (and hire someone who knows it)

Q: Non-technical users need to build workflows
  → n8n (always)
```

---

## Sources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n Queue Mode](https://docs.n8n.io/hosting/scaling/queue-mode/)
- [n8n Prometheus Configuration](https://docs.n8n.io/hosting/configuration/configuration-examples/prometheus/)
- [BullMQ Documentation](https://bullmq.io/)
- [PostgreSQL LISTEN/NOTIFY](https://www.postgresql.org/docs/current/sql-listen.html)
- [The Unreasonable Effectiveness of SKIP LOCKED](https://www.inferable.ai/blog/posts/postgres-skip-locked)
- [Temporal Documentation](https://temporal.io/)
- [Inngest Documentation](https://inngest.com/)
- [Webhook Retry Best Practices](https://hookdeck.com/outpost/guides/outbound-webhook-retry-best-practices)
- [n8n Scaling & Reliability Guide](https://medium.com/@orami98/the-n8n-scaling-reliability-guide-queue-mode-topologies-error-handling-at-scale-and-production-9f33b13d2be8)
