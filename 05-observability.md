# 05 — Observability

## TL;DR

Start with Uptime Kuma on day one (5 minutes to deploy). Add Prometheus + Grafana when you have paying clients. Add GlitchTip for error tracking and Langfuse for LLM observability. OpenTelemetry is the standard — instrument once, export anywhere.

---

## Phase: Solo

### Uptime Kuma (Day 1)

Deploy this before anything else. If your app is down and nobody knows, it's not a product — it's a hobby.

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    restart: unless-stopped
    ports:
      - "3001:3001"
    volumes:
      - uptime_kuma:/app/data
```

After deployment:
1. Add HTTP monitor for your API (`https://api.example.com/health`)
2. Add TCP monitor for PostgreSQL (port 5432)
3. Configure notification: email, Slack, or Telegram
4. Set check interval to 60 seconds

**Status page:** Uptime Kuma includes a public status page. Share it with early clients at `status.example.com`.

**Caveat:** Self-hosting your monitoring on the same VPS creates a single point of failure. If the VPS dies, your monitoring dies with it. For Solo phase, this is acceptable. At Small Team phase, either run Uptime Kuma on a separate $3 VPS or use a free external service (BetterStack free tier, UptimeRobot free tier) as a secondary check.

### Health Check Endpoints

Every service you run should expose a health endpoint:

```typescript
// Minimal health check
app.get('/health', (req, res) => {
    res.json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Better: check dependencies
app.get('/health', async (req, res) => {
    const checks = {
        database: false,
        redis: false,
    };

    try {
        await db.query('SELECT 1');
        checks.database = true;
    } catch {}

    try {
        await redis.ping();
        checks.redis = true;
    } catch {}

    const healthy = Object.values(checks).every(Boolean);
    res.status(healthy ? 200 : 503).json({
        status: healthy ? 'ok' : 'degraded',
        checks,
        version: process.env.APP_VERSION || 'dev',
        uptime: process.uptime(),
    });
});
```

### Structured Logging (Not console.log)

Replace `console.log` with structured JSON logs from day one. You'll thank yourself when debugging production issues.

```typescript
// Use pino (fastest Node.js logger)
import pino from 'pino';

const logger = pino({
    level: process.env.LOG_LEVEL || 'info',
    transport: process.env.NODE_ENV === 'development'
        ? { target: 'pino-pretty' }
        : undefined,
});

// Bad: console.log('User created', userId)
// Good:
logger.info({ userId, email }, 'user created');
logger.error({ err, orderId }, 'payment processing failed');
```

Docker captures JSON logs automatically. Query them with:

```bash
# All logs from your app
docker compose logs app --since 1h | jq '.msg'

# Only errors
docker compose logs app --since 1h | jq 'select(.level >= 50)'
```

---

## Phase: Small Team

### Prometheus + Grafana (When You Have Clients)

Once you have paying clients, "is it up?" isn't enough. You need "how fast is it?" and "how many errors?"

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    restart: unless-stopped
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD}
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3000:3000"
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'app'
    static_configs:
      - targets: ['app:8000']
    metrics_path: '/metrics'

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
```

**Instrument your application:**

```typescript
// Express/Fastify with prom-client
import client from 'prom-client';

// Collect default metrics (CPU, memory, event loop)
client.collectDefaultMetrics();

// Custom business metrics
const httpRequestDuration = new client.Histogram({
    name: 'http_request_duration_seconds',
    help: 'Duration of HTTP requests',
    labelNames: ['method', 'route', 'status_code'],
    buckets: [0.01, 0.05, 0.1, 0.5, 1, 5],
});

// Expose metrics endpoint
app.get('/metrics', async (req, res) => {
    res.set('Content-Type', client.register.contentType);
    res.end(await client.register.metrics());
});
```

**Four metrics that matter:**
1. Request rate (requests/sec by endpoint)
2. Error rate (5xx responses / total responses)
3. Latency (p50, p95, p99 response times)
4. Saturation (CPU, memory, disk, connections)

This is the RED method (Rate, Errors, Duration) plus resource saturation.

### GlitchTip for Error Tracking

GlitchTip is a self-hosted Sentry alternative that uses the Sentry SDK. 512MB RAM, fully functional.

```yaml
services:
  glitchtip:
    image: glitchtip/glitchtip:latest
    restart: unless-stopped
    environment:
      DATABASE_URL: postgres://glitchtip:${GLITCHTIP_DB_PASSWORD}@db:5432/glitchtip
      SECRET_KEY: ${GLITCHTIP_SECRET_KEY}
      GLITCHTIP_DOMAIN: https://errors.example.com
      DEFAULT_FROM_EMAIL: errors@example.com
      EMAIL_URL: smtp://user:pass@smtp.example.com:587
    ports:
      - "8080:8080"
    depends_on:
      - db

  glitchtip-worker:
    image: glitchtip/glitchtip:latest
    restart: unless-stopped
    command: ./bin/run-celery-with-beat.sh
    environment:
      DATABASE_URL: postgres://glitchtip:${GLITCHTIP_DB_PASSWORD}@db:5432/glitchtip
      SECRET_KEY: ${GLITCHTIP_SECRET_KEY}
    depends_on:
      - db
```

**Integration (uses standard Sentry SDK):**

```typescript
import * as Sentry from '@sentry/node';

Sentry.init({
    dsn: 'https://key@errors.example.com/1',
    tracesSampleRate: 0.1,  // 10% of requests for performance
    environment: process.env.NODE_ENV,
});
```

| Feature | GlitchTip (self-hosted) | Sentry (cloud) |
|---------|----------------------|----------------|
| Cost | Free (+ ~$3 VPS RAM) | Free tier: 5k events/mo |
| Data ownership | You own it | Sentry owns it |
| Sentry SDK compatible | Yes | Yes |
| Performance monitoring | Basic | Advanced |
| RAM requirement | 512MB | N/A (cloud) |
| Best for | Self-hosted teams | Cloud-first teams |

### Node Exporter (Host Metrics)

Add system-level monitoring with one container:

```yaml
services:
  node-exporter:
    image: prom/node-exporter:latest
    restart: unless-stopped
    command:
      - '--path.rootfs=/host'
    volumes:
      - '/:/host:ro'
    pid: host
```

This exposes CPU, memory, disk, and network metrics to Prometheus. Build Grafana dashboards with the community [Node Exporter Full dashboard](https://grafana.com/grafana/dashboards/1860-node-exporter-full/) (dashboard ID: 1860).

---

## Phase: Growth

### LGTM Stack (Full Observability)

LGTM = Loki (logs) + Grafana (UI) + Tempo (traces) + Mimir (metrics). One unified stack for everything.

```
┌─────────────────────────────────────────────────┐
│                  Grafana (UI)                    │
│  Logs ←──── Loki                                │
│  Metrics ←── Prometheus / Mimir                  │
│  Traces ←── Tempo                                │
│  Profiles ←── Pyroscope (optional)               │
└─────────────────────────────────────────────────┘
          ↑
   OpenTelemetry Collector
          ↑
   Your Application (instrumented)
```

Grafana Labs provides a ready-to-run Docker Compose stack:

```bash
git clone https://github.com/grafana/docker-otel-lgtm.git
cd docker-otel-lgtm
docker compose up -d
```

This gives you correlated logs, metrics, and traces in a single Grafana UI. Click on a trace span to see the related logs. Click on a log to see the request trace.

### OpenTelemetry (Instrument Once, Export Anywhere)

OpenTelemetry is the vendor-neutral standard. Instrument your code once, then export to Grafana, Datadog, New Relic, or any backend.

```typescript
// tracing.ts — run before anything else
import { NodeSDK } from '@opentelemetry/sdk-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { OTLPMetricExporter } from '@opentelemetry/exporter-metrics-otlp-http';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { PeriodicExportingMetricReader } from '@opentelemetry/sdk-metrics';

const sdk = new NodeSDK({
    serviceName: 'my-api',
    traceExporter: new OTLPTraceExporter({
        url: 'http://otel-collector:4318/v1/traces',
    }),
    metricReader: new PeriodicExportingMetricReader({
        exporter: new OTLPMetricExporter({
            url: 'http://otel-collector:4318/v1/metrics',
        }),
    }),
    instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
```

Auto-instrumentation captures HTTP requests, database queries, Redis calls, and more — with zero code changes to your application.

### Langfuse for LLM Observability

If you ship AI features, you need LLM-specific observability. Langfuse is MIT-licensed and self-hostable.

```yaml
services:
  langfuse:
    image: langfuse/langfuse:latest
    restart: unless-stopped
    environment:
      DATABASE_URL: postgres://langfuse:${LANGFUSE_DB_PASSWORD}@db:5432/langfuse
      NEXTAUTH_SECRET: ${LANGFUSE_SECRET}
      NEXTAUTH_URL: https://langfuse.example.com
    ports:
      - "3100:3000"
```

```typescript
// Instrument LLM calls
import { Langfuse } from 'langfuse';

const langfuse = new Langfuse({
    publicKey: process.env.LANGFUSE_PUBLIC_KEY,
    secretKey: process.env.LANGFUSE_SECRET_KEY,
    baseUrl: 'https://langfuse.example.com',
});

// Trace a generation
const trace = langfuse.trace({ name: 'customer-query' });
const generation = trace.generation({
    name: 'llm-response',
    model: 'claude-sonnet-4-5',
    input: prompt,
    output: response,
    usage: { inputTokens: 150, outputTokens: 300 },
    metadata: { tenantId, userId },
});
```

**What Langfuse tracks:**
- Token usage and cost per trace
- Latency by model and prompt
- User feedback scores
- Prompt version performance comparison
- Eval scores over time

### Alerting

Monitoring without alerts is just pretty graphs. Set up AlertManager:

```yaml
# alertmanager.yml
route:
  receiver: 'slack'
  group_wait: 30s

receivers:
  - name: 'slack'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/xxx'
        channel: '#alerts'
        title: '{{ .CommonLabels.alertname }}'
        text: '{{ .CommonAnnotations.description }}'
```

**Alerts that matter (not noise):**

| Alert | Threshold | Why |
|-------|-----------|-----|
| Service down | 0 healthy instances for 1 min | Critical |
| Error rate spike | >5% 5xx for 5 min | Something broke |
| Latency spike | p95 > 2s for 5 min | Degraded experience |
| Disk usage | >85% | Database about to stop |
| SSL expiry | <14 days | Caddy handles this, but check |
| Backup age | >25 hours | Last backup failed |

---

## Decision Matrix

```
Q: What observability do I need today?
  Just started    → Uptime Kuma + structured logs
  Have clients    → + Prometheus + Grafana
  Shipping AI     → + Langfuse
  >5 engineers    → Full LGTM stack + OpenTelemetry

Q: Error tracking?
  Self-hosted → GlitchTip (512MB, Sentry SDK compatible)
  Cloud       → Sentry free tier (5k events/mo)

Q: LLM observability?
  Self-hosted → Langfuse (MIT, self-hostable)
  Cloud       → Langfuse Cloud or Braintrust

Q: Where do I run monitoring?
  Solo   → Same VPS (acceptable risk)
  Team   → Separate VPS or external secondary check
  Growth → Dedicated observability server
```

---

## Sources

- [Uptime Kuma](https://github.com/louislam/uptime-kuma)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana LGTM Stack](https://grafana.com/go/webinar/getting-started-with-grafana-lgtm-stack/)
- [GlitchTip — Self-hosted Error Tracking](https://glitchtip.com/)
- [Langfuse — LLM Observability](https://langfuse.com/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Node Exporter Full Grafana Dashboard](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)
- [Grafana Docker OTEL LGTM](https://github.com/grafana/docker-otel-lgtm)
