# 07 — Security

## TL;DR

Use Infisical for secrets ($8/user, self-hostable). Use Unkey for API key management and Clerk for user auth. Scan containers with Trivy (free). Run containers as non-root. Never mount the Docker socket without read-only.

---

## Phase: Solo

### Secrets Management

**Do not store secrets in:**
- Git repositories (even private ones)
- `.env` files committed to version control
- Docker images
- CI/CD logs

**Solo phase:** `.env` files on your VPS + GitHub Secrets for CI. That's it.

```bash
# On your VPS
chmod 600 /opt/myapp/.env
chown deploy:deploy /opt/myapp/.env
```

```bash
# .env (never committed to git)
DATABASE_URL=postgresql://myapp:strong-password@db:5432/myapp
JWT_SECRET=your-64-char-random-secret
ANTHROPIC_API_KEY=sk-ant-...
UNKEY_ROOT_KEY=unkey_...
```

Generate strong secrets:

```bash
# 64-character random secret
openssl rand -base64 48
```

### Container Security Basics

**Non-root containers:**

```dockerfile
FROM node:22-slim
WORKDIR /app

# Create non-root user
RUN adduser --system --uid 1001 app

COPY --from=build /app/dist ./dist
COPY --from=deps /app/node_modules ./node_modules

# Switch to non-root
USER app

EXPOSE 8000
CMD ["node", "dist/index.js"]
```

**Why:** If an attacker exploits your application, they get the privileges of the container user. Root inside a container can sometimes escape to root on the host.

**Docker Compose security defaults:**

```yaml
services:
  app:
    image: myapp:latest
    read_only: true              # Read-only filesystem
    security_opt:
      - no-new-privileges:true   # Prevent privilege escalation
    tmpfs:
      - /tmp                     # Writable temp dir
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
```

### Firewall (UFW)

```bash
# Allow only what you need
ufw default deny incoming
ufw default allow outgoing
ufw allow 80/tcp      # HTTP (redirects to HTTPS)
ufw allow 443/tcp     # HTTPS
ufw allow 443/udp     # HTTP/3
# Do NOT allow 22 — use Tailscale SSH instead
ufw enable
```

If you're not using Tailscale, allow SSH from specific IPs only:

```bash
ufw allow from YOUR_IP to any port 22
```

### Automatic Security Updates

```bash
# Install unattended-upgrades (Debian/Ubuntu)
apt install unattended-upgrades
dpkg-reconfigure unattended-upgrades
```

This patches OS-level vulnerabilities automatically. Your containers still need updating via image rebuilds.

---

## Phase: Small Team

### Secrets Management (Infisical)

When multiple developers need access to secrets, `.env` files don't scale. Use Infisical.

| Tool | Self-hosted | Cloud price | Complexity |
|------|------------|-------------|------------|
| **Infisical** | Yes (Docker) | $8/user/mo | Low |
| **Doppler** | No | $21/user/mo | Low |
| **HashiCorp Vault** | Yes | Free (OSS) | High |
| **1Password** | No | $8/user/mo | Low |
| **AWS Secrets Manager** | No | $0.40/secret/mo | Medium |

**Recommendation:** Infisical. Self-hostable, $8/user cloud, Kubernetes-native, CLI and SDK for all languages.

```bash
# Install Infisical CLI
brew install infisical/get-cli/infisical

# Pull secrets into your environment
infisical run -- npm start

# Inject into Docker Compose
infisical run -- docker compose up
```

**HashiCorp Vault** is overkill for teams under 15 engineers. It requires dedicated operational knowledge. Use it when you need dynamic secrets, PKI, or transit encryption.

### API Authentication

Two separate concerns. Don't conflate them:

| Concern | What | Tool |
|---------|------|------|
| **User authentication** | Humans logging in (email/password, OAuth) | Clerk, Auth.js |
| **API key management** | Machines calling your API (M2M, SDKs) | Unkey |

**Unkey for API keys:**

Unkey handles API key creation, revocation, rate limiting, and analytics. You don't build this yourself.

```typescript
import { verifyKey } from '@unkey/api';

// Middleware: verify API key on every request
async function authMiddleware(req, res, next) {
    const key = req.headers['authorization']?.replace('Bearer ', '');
    if (!key) return res.status(401).json({ error: 'Missing API key' });

    const { result, error } = await verifyKey(key);
    if (error || !result.valid) {
        return res.status(403).json({ error: 'Invalid API key' });
    }

    req.tenantId = result.ownerId;
    req.ratelimit = result.ratelimit;
    next();
}
```

**What Unkey gives you (that you shouldn't build):**
- Key creation with expiration dates
- Per-key rate limiting
- Key revocation and rotation
- Usage analytics per key
- RBAC (roles and permissions per key)

**Clerk for user auth:**

Clerk handles sign-up, login, MFA, session management, and OAuth. Pre-built UI components.

```typescript
// Next.js middleware
import { clerkMiddleware } from '@clerk/nextjs/server';

export default clerkMiddleware();

export const config = {
    matcher: ['/dashboard/:path*', '/api/:path*'],
};
```

| Feature | Clerk | Auth.js (NextAuth) | Auth0 |
|---------|-------|-------------------|-------|
| Free tier | 10k MAU | Unlimited | 7.5k MAU |
| Pre-built UI | Yes | No | Partial |
| MFA | Yes | DIY | Yes |
| Setup time | 30 min | 2-4 hours | 1-2 hours |
| Self-hosted | No | Yes | No |
| Vercel native | Yes (Marketplace) | Yes | No |

### Security Scanning in CI

Add to your CI pipeline (see Chapter 06):

```yaml
      # Scan Docker image
      - name: Trivy image scan
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:ci
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

      # Scan dependencies
      - name: Trivy filesystem scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'CRITICAL,HIGH'
```

**Trivy** (free, by Aqua Security):
- Container vulnerabilities
- Dependency vulnerabilities (npm, pip, Go, etc.)
- Infrastructure as Code misconfigurations
- Secret detection in code

**Grype** (free, by Anchore) — use as second scanner:
- Different vulnerability database than Trivy
- Catches things Trivy misses and vice versa

Run both. They're free and take 30 seconds each.

### Dependabot / Renovate

Enable automated dependency updates:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    groups:
      production-dependencies:
        patterns:
          - "*"
        exclude-patterns:
          - "@types/*"
          - "eslint*"
          - "vitest*"
      dev-dependencies:
        dependency-type: "development"
```

Dependabot opens PRs for outdated dependencies. CI runs, you review, you merge. No manual tracking.

---

## Phase: Growth

### Docker Socket Security

The Docker socket (`/var/run/docker.sock`) is the most dangerous file on your server. Any container with access to it can:
- Start new containers as root
- Mount the host filesystem
- Read all secrets from other containers
- Effectively become root on the host

**Rules:**
1. Never mount the Docker socket unless absolutely necessary
2. If you must (Traefik, Portainer), mount read-only: `/var/run/docker.sock:/var/run/docker.sock:ro`
3. Use Docker socket proxy for additional protection:

```yaml
services:
  docker-socket-proxy:
    image: tecnativa/docker-socket-proxy:latest
    environment:
      CONTAINERS: 1    # Allow container listing
      SERVICES: 0      # Deny service management
      TASKS: 0         # Deny task management
      NETWORKS: 0      # Deny network management
      VOLUMES: 0       # Deny volume management
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    ports:
      - "2375:2375"

  traefik:
    image: traefik:v3.2
    # Connect to proxy instead of real socket
    environment:
      DOCKER_HOST: tcp://docker-socket-proxy:2375
```

### Network Segmentation

Separate public-facing and internal services into different Docker networks:

```yaml
services:
  caddy:
    networks: [web, internal]   # Bridge between public and internal

  app:
    networks: [internal]        # Not directly accessible

  db:
    networks: [internal]        # Not directly accessible

  uptime-kuma:
    networks: [internal]        # Admin tools on internal only

networks:
  web:
    driver: bridge
  internal:
    driver: bridge
    internal: true              # No outbound internet access
```

### Security Headers

Configure in your reverse proxy (Caddy):

```
api.example.com {
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "DENY"
        Referrer-Policy "strict-origin-when-cross-origin"
        Permissions-Policy "camera=(), microphone=(), geolocation=()"
        -Server  # Remove server header
    }
    reverse_proxy app:8000
}
```

### Incident Response Checklist

When (not if) a security incident happens:

1. **Contain** — Isolate affected systems (take service offline if needed)
2. **Preserve** — Capture logs, don't destroy evidence
3. **Rotate** — All secrets, API keys, database passwords
4. **Notify** — Users within 72 hours (LGPD/GDPR requirement)
5. **Postmortem** — Document what happened, timeline, fix
6. **Harden** — Fix the vulnerability, add monitoring for recurrence

---

## Decision Matrix

```
Q: How to manage secrets?
  Solo            → .env files on VPS + GitHub Secrets
  Small Team      → Infisical ($8/user or self-hosted)
  Growth/Enterprise → Infisical or HashiCorp Vault

Q: User authentication?
  Quick start     → Clerk (30 min setup, pre-built UI)
  Self-hosted     → Auth.js / Lucia
  Enterprise SSO  → Clerk or Auth0

Q: API key management?
  Always → Unkey (don't build this yourself)

Q: Security scanning?
  Minimum   → Trivy in CI (free)
  Better    → Trivy + Grype in CI (both free)
  Best      → Trivy + Grype + Dependabot + Snyk

Q: Container runtime?
  Always → Non-root user, read-only filesystem
  Always → Resource limits (CPU + memory)
  Always → no-new-privileges security option
```

---

## Sources

- [Infisical — Open Source Secret Management](https://infisical.com/)
- [Unkey — API Key Management](https://unkey.com/)
- [Clerk — User Authentication](https://clerk.com/)
- [Trivy — Comprehensive Security Scanner](https://trivy.dev/)
- [Grype — Vulnerability Scanner](https://github.com/anchore/grype)
- [Docker Security Best Practices](https://docs.docker.com/build/building/best-practices/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Docker Socket Proxy](https://github.com/Tecnativa/docker-socket-proxy)
- [Dependabot Configuration](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file)
