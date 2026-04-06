# Startup Infrastructure Blueprint

A practical, opinionated guide to infrastructure for tech startups building APIs, SaaS products, AI features, and workflow automation. Self-hosted, container-first, boring-technology-approved.

## Who this is for

Technical founders and CTOs of early-stage startups (1-15 engineers) who build software products and want to know exactly what to run, in what order, and why.

## Philosophy

1. **Boring technology wins.** PostgreSQL, Docker, Nginx. Not the latest distributed database.
2. **One VPS is enough.** Until it isn't. Then two.
3. **Add complexity when it hurts.** Not before.
4. **Self-hosted first.** Own your data, control your costs.
5. **Postgres does everything.** Database, queue, cache, search. Add Redis when Postgres sweats.

## Maturity Phases

Every recommendation is tagged with when to adopt it:

| Phase | Team | Clients | Infra budget |
|-------|------|---------|-------------|
| **Solo** | 1 dev | 0-3 | <$50/mo |
| **Small Team** | 2-5 devs | 3-30 | $50-300/mo |
| **Growth** | 5-15 devs | 30-100+ | $300-2000/mo |

## Chapters

| # | Chapter | What it covers |
|---|---------|---------------|
| 01 | [Principles](01-principles.md) | Boring tech, YAGNI, decision framework |
| 02 | [Compute](02-compute.md) | VPS, Docker Compose, when to Kubernetes |
| 03 | [Networking](03-networking.md) | Reverse proxy, SSL, DNS, zero-trust |
| 04 | [Database](04-database.md) | PostgreSQL, backups, PG as queue/broker |
| 05 | [Observability](05-observability.md) | Prometheus, Grafana, uptime, error tracking |
| 06 | [CI/CD](06-ci-cd.md) | GitHub Actions, deploy, rollback |
| 07 | [Security](07-security.md) | Secrets, auth, API keys, scanning |
| 08 | [Compliance](08-compliance.md) | LGPD, GDPR, audit trails, data mapping |
| 09 | [AI Stack](09-ai-stack.md) | LLM gateway, observability, prompts, RAG |
| 10 | [Automation](10-automation.md) | n8n, webhooks, event-driven, background jobs |
| 11 | [Cost Model](11-cost-model.md) | Budget by phase, VPS vs cloud |
| 12 | [Decision Records](decisions/) | ADRs for each major choice |

## Templates

Ready-to-use configs in [`templates/`](templates/):

- `docker-compose.base.yml` — App + DB + Redis
- `docker-compose.observability.yml` — Prometheus + Grafana + Loki
- `prometheus.yml` — Scrape config
- `.github/workflows/ci.yml` — Lint, test, build, scan, deploy
- `.env.example` — All env vars documented
- `Caddyfile` — Reverse proxy with auto-HTTPS
- `backup.sh` — PostgreSQL backup to S3

## How to use this

**Starting a new project?** Read chapters 01-04, copy the templates, ship.

**Adding observability?** Read chapter 05, copy `docker-compose.observability.yml`.

**Adding AI features?** Read chapter 09.

**Discussing with your AI assistant?** Open any chapter and say "let's evolve this for my context".

## Sources

Based on 200+ references from production deployments, official docs, and real startup case studies (April 2026). Full list in each chapter.

## License

MIT
