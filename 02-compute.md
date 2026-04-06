# 02 — Compute

## TL;DR

Start with a single VPS running Docker Compose. Move to Kubernetes only at 50+ containers across 3+ nodes. Coolify is a free self-hosted PaaS if you want a UI.

---

## Phase: Solo

### The Single VPS

**Recommended:** Hetzner CX32 (4 vCPU, 8GB RAM, 80GB SSD) — ~€8/mo

This runs your entire stack:

```
┌─────────────────────────────────────────┐
│ VPS (4 vCPU, 8GB RAM)                   │
│                                         │
│  ┌──────────┐  ┌──────────┐             │
│  │ App API  │  │ Postgres │             │
│  │ (port 8k)│  │ (5432)   │             │
│  └──────────┘  └──────────┘             │
│  ┌──────────┐  ┌──────────┐             │
│  │  Caddy   │  │   n8n    │             │
│  │  (443)   │  │ (5678)   │             │
│  └──────────┘  └──────────┘             │
│  ┌──────────┐                           │
│  │  Uptime  │                           │
│  │  Kuma    │                           │
│  └──────────┘                           │
└─────────────────────────────────────────┘
```

**Why Hetzner?**
- 4-5x cheaper than AWS for equivalent compute
- Flat-rate pricing (no surprise bills)
- 20TB included traffic (AWS charges per GB)
- EU data centers (GDPR-friendly)
- Own hardware = consistent performance

| Provider | 4vCPU/8GB | Bandwidth | Annual cost |
|----------|-----------|-----------|------------|
| Hetzner | €8/mo | 20TB included | ~€96 |
| DigitalOcean | $48/mo | 5TB included | ~$576 |
| AWS EC2 (t3.large) | ~$60/mo | $0.09/GB extra | ~$720+ |

### Docker Compose in Production

Docker Compose is a legitimate production deployment tool for single-server applications.

**Production-ready requirements:**

```yaml
services:
  app:
    image: myapp:${VERSION:-latest}
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

**Checklist for production Docker Compose:**
- [ ] `restart: unless-stopped` on all services
- [ ] Health checks on all services
- [ ] Resource limits (CPU + memory)
- [ ] Log rotation configured
- [ ] Named volumes for persistent data
- [ ] `.env` file with all config (not hardcoded)
- [ ] `docker-compose.prod.yml` override for production settings

### Multi-stage Dockerfile Pattern

Separate dependency installation from code to maximize layer caching:

```dockerfile
# Stage 1: Dependencies (cached when deps don't change)
FROM node:22-slim AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Build (cached when source doesn't change)  
FROM deps AS build
COPY . .
RUN npm run build

# Stage 3: Runtime (minimal image)
FROM node:22-slim
WORKDIR /app
RUN adduser --system --uid 1001 app
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER app
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s CMD curl -f http://localhost:8000/health || exit 1
CMD ["node", "dist/index.js"]
```

**Result:** Code-only changes rebuild in ~5s instead of ~140s.

---

## Phase: Small Team

### Self-Hosted PaaS (Optional)

If you want a UI instead of raw Docker Compose:

| Tool | Best for | Docker Compose support | Cost |
|------|---------|----------------------|------|
| **Coolify** | Most teams | Full support | Free (self-hosted) |
| **CapRover** | Simple apps | Limited | Free (self-hosted) |
| **Dokku** | CLI purists | None | Free (self-hosted) |

**Coolify** is the 2026 winner: clean UI, built-in database management, S3 backups, multi-server SSH management from one panel.

### Second Server

When the single VPS isn't enough, separate concerns:

```
Server 1: Application          Server 2: Data
┌──────────────────┐           ┌──────────────────┐
│ App API          │           │ PostgreSQL       │
│ n8n              │──────────→│ Redis            │
│ Caddy            │           │ Backups          │
│ Monitoring       │           │                  │
└──────────────────┘           └──────────────────┘
```

**Split criteria:**
- Database uses >50% of server RAM consistently
- App and DB compete for disk I/O
- You need database replication for HA

---

## Phase: Growth

### When to Kubernetes

**Migrate when ALL of these are true:**
- 50+ containers
- 3+ physical/virtual nodes
- You need auto-scaling
- You need zero-downtime rolling updates
- Someone on the team knows Kubernetes in production

**Don't migrate because:**
- "We should be ready for scale"
- "Everyone uses it"
- A blog post said so

### Migration Path

```
Docker Compose → Docker Swarm (easy step) → Kubernetes (big step)
```

Docker Swarm is often the forgotten middle ground: multi-node orchestration with the same `docker-compose.yml` syntax. It handles 90% of scaling needs without Kubernetes complexity.

**Tool:** [Kompose](https://kompose.io/) converts Docker Compose to Kubernetes manifests automatically.

### Managed Kubernetes (if you must)

| Provider | Managed K8s | Starting cost |
|----------|------------|--------------|
| Hetzner | hcloud k8s | €14/mo (3 nodes) |
| DigitalOcean | DOKS | $36/mo (3 nodes) |
| AWS | EKS | $73/mo + nodes |
| GCP | GKE | Free control plane + nodes |

---

## Decision Matrix

```
Q: How many containers?
  <10  → Docker Compose, single server
  10-50 → Docker Compose or Docker Swarm
  50+  → Kubernetes (probably)

Q: How many servers?
  1   → Docker Compose
  2-5 → Docker Swarm or Coolify multi-server
  5+  → Kubernetes

Q: Do you have a DevOps person?
  No  → Docker Compose + Coolify
  Yes → Whatever they're comfortable with
```

---

## Sources

- [Docker Compose in Production — Docker Docs](https://docs.docker.com/compose/how-tos/production/)
- [Coolify vs CapRover 2026](https://blog.canadianwebhosting.com/coolify-vs-caprover-self-hosted-paas-2026/)
- [Hetzner vs AWS 2026](https://gartsolutions.com/hetzner-vs-aws/)
- [Docker vs Kubernetes in 2026](https://tech-insider.org/docker-vs-kubernetes-2026/)
- [AWS and Azure Are at Least 4x-10x More Expensive Than Hetzner](https://learn.umh.app/blog/aws-and-azure-are-at-least-4x-10x-more-expensive-than-hetzner/)
