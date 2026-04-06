# 06 — CI/CD

## TL;DR

GitHub Actions for everything. Lint, typecheck, test, build, security scan in CI. Deploy via SSH + `docker compose up`. Use release-please for automatic versioning and changelogs.

---

## Phase: Solo

### GitHub Actions (The Default)

GitHub Actions is free for public repos and has 2,000 minutes/month for private repos. That covers most startups for years.

**Minimal CI workflow:**

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - run: npm ci

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npm run typecheck

      - name: Test
        run: npm run test
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test

      - name: Build
        run: npm run build
```

This runs on every push and PR. Catches issues before they reach production.

### The CI Pipeline Order

Run checks in this order — fail fast on cheap checks:

```
1. Lint        (~10s)   — Catch style issues, unused vars
2. Typecheck   (~15s)   — Catch type errors
3. Test        (~30s+)  — Catch logic errors
4. Build       (~20s)   — Catch build errors
5. Scan        (~30s)   — Catch security vulnerabilities
```

If lint fails, don't bother running tests. Saves CI minutes.

### Deploy via SSH (Simplest Production Deploy)

For a single VPS, deploy by SSHing in and pulling the latest:

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  ci:
    # ... (run CI first, same as above)

  deploy:
    needs: ci
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.VPS_HOST }}
          username: deploy
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /opt/myapp
            git pull origin main
            docker compose build --no-cache app
            docker compose up -d --force-recreate app
            docker compose exec -T app npm run migrate
            docker image prune -f
```

**Required GitHub Secrets:**
- `VPS_HOST` — Your server IP
- `VPS_SSH_KEY` — SSH private key for `deploy` user

**Create a deploy user (not root):**

```bash
# On your VPS
adduser --disabled-password deploy
usermod -aG docker deploy
mkdir -p /home/deploy/.ssh
# Add your CI public key to authorized_keys
```

### Rollback Procedure

Docker makes rollback trivial. Tag every deployment:

```bash
# In your deploy script
VERSION=$(git rev-parse --short HEAD)
docker compose build --build-arg VERSION=$VERSION app
docker tag myapp:latest myapp:$VERSION

# Deploy
docker compose up -d app

# If something breaks — rollback in seconds:
docker compose down app
docker tag myapp:$PREVIOUS_VERSION myapp:latest
docker compose up -d app
```

**Faster approach:** Keep the previous image tagged. Rollback is just `docker compose up -d` with the old tag.

---

## Phase: Small Team

### Security Scanning (Free)

Add vulnerability scanning to CI. Trivy scans your Docker images, dependencies, and IaC:

```yaml
      - name: Build Docker image
        run: docker build -t myapp:ci .

      - name: Trivy vulnerability scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:ci'
          format: 'table'
          exit-code: '1'           # Fail CI on HIGH/CRITICAL
          severity: 'CRITICAL,HIGH'
          ignore-unfixed: true
```

**Trivy scans:**
- Container image vulnerabilities (OS packages, language deps)
- `package-lock.json` / `requirements.txt` vulnerabilities
- Dockerfile misconfigurations
- Terraform/CloudFormation misconfigurations

**Cost:** Free. Zero reason not to run it.

Add Grype as a second scanner for defense-in-depth:

```yaml
      - name: Grype vulnerability scan
        uses: anchore/scan-action@v6
        with:
          image: 'myapp:ci'
          fail-build: true
          severity-cutoff: high
```

### release-please for Automatic Releases

release-please reads your Conventional Commits and automatically:
1. Creates a release PR with changelog + version bump
2. When merged, creates a GitHub Release + git tag
3. No manual versioning, no manual changelog writing

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          release-type: node
```

**How it works:**

```
git commit -m "feat: add user dashboard"     → minor bump (1.2.0)
git commit -m "fix: correct login redirect"  → patch bump (1.2.1)
git commit -m "feat!: new auth system"       → major bump (2.0.0)
git commit -m "docs: update README"          → no bump
```

release-please accumulates commits into a single PR. When you merge it, the release is created. Your changelog is always accurate and always up to date.

### Branch Protection

Enable on GitHub:
- Require PR reviews before merging
- Require CI to pass before merging
- Require branches to be up to date with main
- Require signed commits (optional, but good practice)

### Caching for Faster CI

Cache `node_modules` and Docker layers to cut CI time in half:

```yaml
      - uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'   # Caches ~/.npm automatically

      - name: Docker layer cache
        uses: docker/build-push-action@v6
        with:
          context: .
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Typical improvement: CI drops from 3-4 minutes to 1-2 minutes.

---

## Phase: Growth

### Docker Registry

When multiple servers pull images, push built images to a registry:

```yaml
  deploy:
    needs: ci
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Deploy
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.VPS_HOST }}
          username: deploy
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            docker pull ghcr.io/myorg/myapp:${{ github.sha }}
            cd /opt/myapp
            VERSION=${{ github.sha }} docker compose up -d --force-recreate app
```

**GitHub Container Registry (ghcr.io):**
- Free for public images
- 500MB free for private images
- Integrated with GitHub Actions (no extra secrets)

### Environment Promotion

```
Feature branch → PR → main → staging → production
                  ↑      ↑        ↑          ↑
               CI runs  CI runs  Auto-deploy  Manual approve
```

```yaml
  deploy-staging:
    needs: ci
    if: github.ref == 'refs/heads/main'
    environment: staging
    # ... deploy to staging server

  deploy-production:
    needs: deploy-staging
    environment: production  # Requires manual approval in GitHub
    # ... deploy to production server
```

Configure environments in GitHub Settings > Environments:
- **staging**: auto-deploy on merge
- **production**: require manual approval from 1+ reviewers

### Matrix Testing

Test across Node versions and operating systems:

```yaml
    strategy:
      matrix:
        node-version: [20, 22]
        os: [ubuntu-latest]
    runs-on: ${{ matrix.os }}
```

### CI Monitoring

Add a badge to your README:

```markdown
![CI](https://github.com/myorg/myapp/actions/workflows/ci.yml/badge.svg)
```

Track CI health over time. If CI takes >5 minutes or flakes >5% of the time, fix it. Slow CI kills developer velocity.

---

## Decision Matrix

```
Q: What CI provider?
  Using GitHub     → GitHub Actions (obvious)
  Using GitLab     → GitLab CI (built-in)
  Using Bitbucket  → Bitbucket Pipelines

Q: How to deploy?
  1 server         → SSH + docker compose up
  2-5 servers      → SSH + docker compose up (per server)
  5+ servers       → Kubernetes + ArgoCD/FluxCD

Q: Version management?
  Conventional Commits → release-please (automatic)
  Manual releases      → git tag + GitHub Release

Q: Security scanning?
  Always → Trivy (free, no excuse)
  Extra  → Trivy + Grype (defense-in-depth)

Q: How fast should CI be?
  Target: <3 minutes
  Acceptable: <5 minutes
  Fix it: >5 minutes (add caching, parallelize)
```

---

## Sources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Trivy — Container Security Scanner](https://trivy.dev/)
- [Grype — Vulnerability Scanner](https://github.com/anchore/grype)
- [release-please — Automated Releases](https://github.com/googleapis/release-please)
- [Docker Build Push Action](https://github.com/docker/build-push-action)
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [GitHub Actions Caching](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows)
