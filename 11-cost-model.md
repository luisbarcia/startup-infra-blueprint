# 11 — Cost Model

## TL;DR

Solo phase: ~$50/month. Small Team: ~$150-300/month. Growth: ~$500-2,000/month. Self-hosted VPS is 4-5x cheaper than cloud. Know exactly where your money goes.

---

## Phase: Solo (~$30-60/month)

### Component Breakdown

| Component | Tool | Monthly cost |
|-----------|------|-------------|
| Compute | Hetzner CX32 (4 vCPU, 8GB RAM) | $9 |
| Domain | Namecheap / Cloudflare | $1 |
| DNS + DDoS | Cloudflare (free tier) | $0 |
| HTTPS | Caddy (auto Let's Encrypt) | $0 |
| Database | PostgreSQL (on VPS) | $0 |
| Monitoring | Uptime Kuma (on VPS) | $0 |
| CI/CD | GitHub Actions (free tier) | $0 |
| Error tracking | GlitchTip (on VPS) or Sentry free | $0 |
| Email (transactional) | Resend (free: 3k emails/mo) | $0 |
| Secrets | .env files on VPS | $0 |
| Backups | pg_dump + Backblaze B2 (10GB) | $1 |
| **Total** | | **~$11/month** |

**With LLM features add:**

| Component | Tool | Monthly cost |
|-----------|------|-------------|
| LLM API | Anthropic (Haiku for budget) | $10-30 |
| LLM observability | Langfuse (on VPS) | $0 |
| **Total with AI** | | **~$30-50/month** |

### The $100/year Stack

It's possible to run a production SaaS for under $100/year:

```
Hetzner CX22 (2 vCPU, 4GB): €4/mo × 12  = €48
Domain:                       $12/year     = $12
Backblaze B2 (10GB):          ~$1/mo × 12  = $12
────────────────────────────────────────────────
Total:                                     ~$72/year
```

This runs: your API, PostgreSQL, Caddy, Uptime Kuma, and one more service (n8n or Grafana). Supports 10,000-50,000 daily active users depending on workload.

### VPS vs Cloud: The Real Numbers

| Spec | Hetzner | DigitalOcean | AWS EC2 |
|------|---------|-------------|---------|
| **4 vCPU, 8GB RAM** | €8/mo ($9) | $48/mo | ~$60/mo |
| **Bandwidth (20TB)** | Included | 5TB included | $0.09/GB extra |
| **Annual cost** | ~$108 | ~$576 | ~$720+ |
| **Savings vs AWS** | 6.7x cheaper | 1.25x cheaper | Baseline |

**Why Hetzner is cheap:**
- Owns hardware (doesn't rent from upstream)
- 25+ years operational efficiency
- European data centers (lower operating costs)
- No ecosystem tax (no managed services markup)

**When cloud makes sense:**
- AWS Activate credits ($100k free)
- Need managed services (SageMaker, Bedrock, Lambda)
- Need multi-region with managed failover
- Compliance requires specific cloud certifications

---

## Phase: Small Team (~$150-300/month)

### Component Breakdown

| Component | Tool | Monthly cost |
|-----------|------|-------------|
| Compute (app) | Hetzner CX32 (4 vCPU, 8GB) | $9 |
| Compute (data) | Hetzner CX32 (4 vCPU, 8GB) | $9 |
| Domain | Namecheap / Cloudflare | $1 |
| DNS + CDN | Cloudflare (free tier) | $0 |
| Database | PostgreSQL (dedicated server) | $0 (self-hosted) |
| Redis | Redis on data server | $0 (self-hosted) |
| Monitoring | Prometheus + Grafana (on VPS) | $0 |
| Uptime | Uptime Kuma (on VPS) | $0 |
| Error tracking | GlitchTip (on VPS) | $0 |
| CI/CD | GitHub Actions (free tier) | $0 |
| Secrets | Infisical (3 users) | $24 |
| API keys | Unkey (free: 1k verifications/day) | $0 |
| Auth | Clerk (free: 10k MAU) | $0 |
| Backups | pgBackRest + Backblaze B2 (50GB) | $3 |
| Email (transactional) | Resend (5k emails/mo) | $0 |
| n8n | Self-hosted (on app server) | $0 |
| **Total (no AI)** | | **~$46/month** |

**With LLM features:**

| Component | Tool | Monthly cost |
|-----------|------|-------------|
| LLM API | Anthropic (Sonnet, moderate usage) | $50-150 |
| LLM observability | Langfuse (self-hosted) | $0 |
| LLM evals | Promptfoo (nightly, ~$30/mo API) | $30 |
| **Total with AI** | | **~$130-230/month** |

### Split Architecture Cost

When you split to two servers:

```
Server 1: Application ($9/mo)     Server 2: Data ($9/mo)
┌────────────────────┐            ┌────────────────────┐
│ Caddy              │            │ PostgreSQL         │
│ App API            │◄──────────►│ Redis              │
│ n8n                │  Private   │ Backups            │
│ Uptime Kuma        │  VLAN      │                    │
│ Prometheus/Grafana │            │                    │
└────────────────────┘            └────────────────────┘

Total: $18/mo + $1 domain + $3 backups = $22/mo base
```

### Cost Comparison: Self-Hosted vs Managed

| Service | Self-hosted cost | Managed equivalent | Managed cost |
|---------|-----------------|-------------------|-------------|
| PostgreSQL | $0 (on VPS) | Supabase Pro | $25/mo |
| Redis | $0 (on VPS) | Upstash Pro | $10/mo |
| n8n | $0 (on VPS) | n8n Cloud Starter | $20/mo |
| Monitoring | $0 (Prometheus) | Datadog Pro | $15/mo per host |
| Error tracking | $0 (GlitchTip) | Sentry Team | $26/mo |
| Auth | $0 (Auth.js) | Clerk Pro | $25/mo |
| **Total** | **$0** (on $18 VPS) | | **$121/mo** |

Self-hosting saves ~$100/month but costs your time. The trade-off is worth it if you're comfortable with Linux administration. If ops work makes you miserable, pay for managed services.

---

## Phase: Growth (~$500-2,000/month)

### Component Breakdown

| Component | Tool | Monthly cost |
|-----------|------|-------------|
| Compute (3 app servers) | Hetzner CX42 (8 vCPU, 16GB) x3 | $60 |
| Compute (data) | Hetzner CX52 (16 vCPU, 32GB) | $36 |
| Load balancer | Hetzner LB11 | $6 |
| Domain | Cloudflare | $1 |
| DNS + CDN + WAF | Cloudflare Pro | $20 |
| Database | PostgreSQL (dedicated, replicated) | $0 (self-hosted) |
| Redis | Redis cluster | $0 (self-hosted) |
| Monitoring | Full LGTM stack | $0 (self-hosted) |
| Error tracking | GlitchTip | $0 (self-hosted) |
| LLM observability | Langfuse | $0 (self-hosted) |
| CI/CD | GitHub Actions (Team plan) | $4/user |
| Secrets | Infisical (10 users) | $80 |
| API keys | Unkey (Pro) | $25 |
| Auth | Clerk (Pro) | $25 |
| Backups | pgBackRest + S3 (500GB) | $12 |
| Email | Resend (50k/mo) | $20 |
| n8n | Queue mode (3 workers) | $0 (self-hosted) |
| **Total (no AI)** | | **~$300-350/month** |

**With LLM features:**

| Component | Tool | Monthly cost |
|-----------|------|-------------|
| LLM API | Anthropic (multi-model, heavy usage) | $200-1,000 |
| LLM gateway | LiteLLM (self-hosted) | $0 |
| LLM evals | Promptfoo | $50 |
| Vector DB | pgvector (on existing PG) | $0 |
| **Total with AI** | | **~$550-1,400/month** |

### Cost by Category

At growth phase, your spend distributes roughly like this:

| Category | % of budget | Monthly range |
|----------|-----------|---------------|
| Compute (VPS/servers) | 30-40% | $100-400 |
| LLM APIs | 20-50% | $100-1,000 |
| SaaS tools (auth, secrets, keys) | 10-15% | $50-150 |
| Networking (CDN, DNS, LB) | 3-5% | $20-50 |
| Storage (backups, S3) | 2-3% | $10-30 |
| CI/CD | 2-3% | $10-30 |

**LLM costs dominate at growth phase.** This is why model routing (70/20/10 rule) and prompt caching (45-80% savings) matter more than shaving $5 off your VPS bill.

---

## Cost Optimization Checklist

### Quick Wins

| Action | Savings | Effort |
|--------|---------|--------|
| Switch from AWS to Hetzner | 4-5x compute cost | Medium (migration) |
| Enable LLM prompt caching | 45-80% on LLM costs | Low (config change) |
| Model routing (budget/mid/premium) | 50-70% on LLM costs | Low (code change) |
| Use free tiers (Clerk, Unkey, Sentry) | $50-100/mo | None |
| Self-host monitoring (Prometheus) | $15-50/mo | Medium |
| Compress Docker images (multi-stage) | Faster deploys, less bandwidth | Low |
| Docker log rotation | Prevents disk full | Low (config) |

### When to Spend More

| Signal | Action | Why |
|--------|--------|-----|
| p95 latency >500ms | Upgrade VPS or add replica | User experience |
| Disk >80% | Upgrade storage or archive | Database crashes at 100% |
| CI takes >5 min | Upgrade runners or add caching | Developer velocity |
| Error rate >1% | Invest in monitoring + debugging | Revenue impact |
| 3AM pages | Add redundancy | Your sleep matters |

### Budget Alerts

Set up spending alerts before you get a surprise bill:

```bash
# LLM API — check daily spend
# Add to your monitoring dashboard
curl -s https://api.anthropic.com/v1/usage \
    -H "x-api-key: $ANTHROPIC_API_KEY" | jq '.daily_cost'

# Alert if daily LLM spend > 2x 7-day average
# (Implement in your monitoring system)
```

For cloud providers:
- **Hetzner:** Fixed pricing, no surprise bills
- **AWS:** Set billing alarms in CloudWatch
- **Vercel:** Set spend limits in dashboard
- **Anthropic:** Set monthly spend caps in console

---

## Budget Templates

### Template A: Bootstrapped MVP

```
Monthly budget: $50

Hetzner CX32 (4vCPU/8GB):     $9
Domain + DNS:                   $1
Backblaze B2 backups:           $1
LLM API (light usage):         $20
Buffer:                        $19
────────────────────────────────
Total:                         $50
```

### Template B: Small Team (Funded)

```
Monthly budget: $300

2x Hetzner CX32:              $18
Cloudflare Pro:                $20
Infisical (5 users):           $40
Unkey Pro:                     $25
Backups (B2 + pgBackRest):     $5
LLM API (moderate):           $100
Email (Resend):                $20
Buffer:                        $72
────────────────────────────────
Total:                        $300
```

### Template C: Growth Phase

```
Monthly budget: $1,500

3x Hetzner CX42 (app):        $60
1x Hetzner CX52 (data):       $36
Hetzner LB + private net:      $8
Cloudflare Pro:                $20
Infisical (10 users):          $80
Unkey Pro:                     $25
Clerk Pro:                     $25
Backups (S3):                  $15
LLM API (heavy):             $800
Email (Resend):                $20
CI/CD (GitHub Team):           $40
Promptfoo evals:               $50
Buffer:                       $321
────────────────────────────────
Total:                      $1,500
```

---

## Decision Matrix

```
Q: Should I use cloud or self-hosted?
  No funding, ops-comfortable  → Self-hosted (Hetzner)
  Funded with cloud credits    → Cloud (AWS Activate, etc.)
  Hate ops, have budget        → Managed PaaS (Vercel + Railway)

Q: When to upgrade servers?
  CPU consistently >70%       → Upgrade or add server
  RAM consistently >80%       → Upgrade
  Disk >80%                   → Upgrade immediately
  Network saturated           → Add CDN or upgrade bandwidth

Q: How to reduce LLM costs?
  1. Prompt caching (biggest impact)
  2. Model routing (use cheap models for simple tasks)
  3. Reduce context size (send less data)
  4. Cache LLM responses (Redis, same input = same output)
  5. Set budget caps per tenant/feature

Q: When is it worth paying for managed services?
  Your time costs > the service → Pay for managed
  You debug infra instead of building product → Pay for managed
  You're the only ops person and you're burning out → Pay for managed
```

---

## Sources

- [Hetzner Cloud Pricing](https://www.hetzner.com/cloud/)
- [AWS vs Hetzner Cost Comparison](https://learn.umh.app/blog/aws-and-azure-are-at-least-4x-10x-more-expensive-than-hetzner/)
- [Backblaze B2 Pricing](https://www.backblaze.com/cloud-storage/pricing)
- [Anthropic API Pricing](https://www.anthropic.com/pricing)
- [Infisical Pricing](https://infisical.com/pricing)
- [Unkey Pricing](https://unkey.com/pricing)
- [Clerk Pricing](https://clerk.com/pricing)
- [Resend Pricing](https://resend.com/pricing)
- [The Cloud Exit Strategy: $5/Month SaaS](https://dev.to/the_nortern_dev/the-cloud-exit-strategy-how-to-run-a-production-saas-for-5month-51fi)
