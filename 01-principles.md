# 01 — Principles

## TL;DR

Choose boring technology. Run on one server. Add complexity only when it hurts. PostgreSQL is your entire backend infrastructure until proven otherwise.

---

## Choose Boring Technology

> "Users don't care about your tech stack. They care if the button works when they click it."

Boring technology has solved problems, bugs have been found, tutorials have been written, and Stack Overflow answers exist. PostgreSQL, Docker, Nginx, GitHub Actions — these are 10-20 year old tools with massive ecosystems.

**The cost of exciting technology:**
- Learning curve for the team
- Fewer people who know how to debug it
- Edge cases nobody has hit before
- Migration cost when it doesn't work out

**The cost of boring technology:**
- None. That's the point.

### The Innovation Token Budget

You have 3 innovation tokens. Spend them on what differentiates your product, not on your database or CI pipeline.

| Token | Spend on | Don't spend on |
|-------|---------|---------------|
| 1 | Your core product differentiator | Database choice |
| 2 | AI/ML if it's your product | Container orchestration |
| 3 | Maybe one bet on a new tool | Deployment pipeline |

---

## One Server Is Enough

A single VPS with 4 vCPU and 8GB RAM runs:
- API server (Node.js/Python/Go)
- PostgreSQL
- Redis (when needed)
- n8n (automation)
- Reverse proxy
- Monitoring stack

This handles 10,000-50,000 daily active users. Most startups never need more than this before they either fail or raise money to hire a DevOps person.

**When to add a second server:**
- Database needs dedicated resources (CPU-bound queries)
- Monitoring stack competes with app for resources
- You need geographic redundancy

**When to move to Kubernetes:**
- 50+ containers across 3+ nodes
- You need auto-scaling and zero-downtime rolling updates
- You have someone who knows Kubernetes (not "wants to learn")

---

## Add Complexity When It Hurts

| Symptom | Solution | NOT the solution |
|---------|----------|-----------------|
| Slow queries | Add indexes, optimize SQL | Switch to MongoDB |
| Need caching | PostgreSQL materialized views | Add Redis |
| Still need caching | Add Redis | Add Memcached + Redis |
| Need background jobs | PostgreSQL SKIP LOCKED | Add RabbitMQ |
| Need real-time | PostgreSQL LISTEN/NOTIFY | Add Kafka |
| >10k events/sec sustained | Add Redis Streams | Add Kafka |
| >100k events/sec sustained | Add Kafka | Re-architect everything |

### The "Do I Need This?" Checklist

Before adding any new infrastructure component, answer:

1. Can PostgreSQL do this? (Usually yes)
2. Am I solving an actual problem or a hypothetical one?
3. Will I regret this at 3 AM when it breaks?
4. Can my team debug this without me?

If any answer is no, don't add it.

---

## PostgreSQL Does Everything

PostgreSQL is not just a database. It replaces 5+ tools:

| Need | Typical tool | PostgreSQL equivalent |
|------|-------------|---------------------|
| Relational DB | MySQL, MariaDB | PostgreSQL (obviously) |
| Document store | MongoDB | JSONB columns |
| Full-text search | Elasticsearch | `tsvector` + `tsquery` |
| Job queue | RabbitMQ, SQS | `SKIP LOCKED` + `LISTEN/NOTIFY` |
| Vector search (AI) | Pinecone, Qdrant | `pgvector` extension |
| Time-series | TimescaleDB | TimescaleDB extension (same PG) |
| Pub/sub | Redis, NATS | `LISTEN/NOTIFY` |

**When PostgreSQL is NOT enough:**
- >10k messages/sec sustained throughput → Add Redis Streams
- >50M vectors with sub-10ms latency → Dedicated vector DB (Qdrant)
- Real-time leaderboards / session cache → Redis
- >100k events/sec → Kafka

For 95% of startups, PostgreSQL alone covers years 1-3.

---

## Decision Framework

When choosing any technology:

```
1. Does the boring option work? → Use it.
2. Is there a PostgreSQL extension? → Use it.
3. Is there a single-binary tool? → Prefer it.
4. Is it self-hostable? → Prefer it.
5. Does it have >10k GitHub stars? → Safer bet.
6. Can you explain it in one sentence? → Good sign.
```

---

## Sources

- [My 2026 Tech Stack is Boring as Hell](https://dev.to/the_nortern_dev/my-2026-tech-stack-is-boring-as-hell-and-that-is-the-point-20c1)
- [Choose Boring Technology — Dan McKinley](https://mckinley.cc/blog/choose-boring-technology.html)
- [PostgreSQL Just Got a Major Upgrade: 3 Hidden Features That Replace Entire Tools](https://dwickyferi.medium.com/postgresql-just-got-a-major-upgrade-3-hidden-features-that-replace-entire-tools-2f128448cf56)
- [The Unreasonable Effectiveness of SKIP LOCKED in PostgreSQL](https://www.inferable.ai/blog/posts/postgres-skip-locked)
