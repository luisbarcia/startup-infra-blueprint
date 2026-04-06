# 03 — Networking

## TL;DR

Use Caddy for automatic HTTPS with zero config. Add Tailscale for private access to admin tools. Move to Traefik only when you have 10+ Docker services that need dynamic routing.

---

## Phase: Solo

### Caddy: The Default Reverse Proxy

**Recommended:** Caddy v2 — automatic HTTPS, zero config, single binary.

Caddy handles everything most startups fight with for days:
- Automatic Let's Encrypt certificate provisioning and renewal
- HTTP/2 and HTTP/3 out of the box
- Reverse proxy with health checks
- No config file for simple setups

```
Caddyfile (entire config):

api.example.com {
    reverse_proxy app:8000
}

n8n.example.com {
    reverse_proxy n8n:5678
}

status.example.com {
    reverse_proxy uptime-kuma:3001
}
```

That's it. Three subdomains, three backends, automatic HTTPS. No certbot cron jobs, no Nginx config debugging, no SSL renewal failures at 3 AM.

**Docker Compose setup:**

```yaml
services:
  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"  # HTTP/3
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data       # TLS certificates
      - caddy_config:/config
    networks:
      - web

volumes:
  caddy_data:
  caddy_config:
```

**Why not Nginx?**

| Aspect | Caddy | Nginx |
|--------|-------|-------|
| Auto HTTPS | Built-in | certbot + cron job |
| Config complexity | 5 lines | 40+ lines |
| HTTP/3 | Built-in | Compile from source |
| Hot reload | Automatic | `nginx -s reload` |
| Memory | ~20MB | ~5MB |
| Startup footprint | Single binary | Multiple files |

Nginx uses less memory. That's the only advantage for a solo founder. Everything else is unnecessary friction.

### DNS Setup

Point your domain to your VPS:

```
A     example.com      → 203.0.113.10
A     *.example.com    → 203.0.113.10   # Wildcard for subdomains
AAAA  example.com      → 2001:db8::1    # IPv6 (if available)
```

**DNS providers that work well:**
- Cloudflare (free tier) — fast propagation, DDoS protection, DNS-only mode
- Hetzner DNS (free with VPS) — simple, no extras
- Route 53 (AWS) — $0.50/zone/month, only if you're already on AWS

Use Cloudflare in DNS-only mode (orange cloud off) when Caddy handles HTTPS. Turn proxy on only if you need DDoS protection or WAF.

### Securing Admin Tools

Admin panels (n8n, Grafana, Uptime Kuma) should not be publicly accessible.

**Option 1: Caddy basic auth (simplest)**

```
n8n.example.com {
    basicauth {
        admin $2a$14$... # bcrypt hash via `caddy hash-password`
    }
    reverse_proxy n8n:5678
}
```

**Option 2: Tailscale (better)**

Expose admin tools only on your Tailscale network. No public access, no auth to configure, no attack surface.

```yaml
services:
  tailscale:
    image: tailscale/tailscale:latest
    hostname: my-server
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}
      - TS_STATE_DIR=/var/lib/tailscale
    volumes:
      - tailscale_data:/var/lib/tailscale
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    network_mode: host
```

After Tailscale is running, admin tools are accessible at `http://my-server:5678` from your laptop — but invisible from the internet.

---

## Phase: Small Team

### Cloudflare Tunnel (Zero-Trust Access)

When multiple people need access to internal tools, Cloudflare Tunnel replaces VPN complexity:

```
┌──────────────┐     ┌─────────────────┐     ┌──────────────┐
│  Developer   │────→│  Cloudflare     │────→│  VPS         │
│  (anywhere)  │     │  (auth + proxy) │     │  (no open    │
│              │     │                 │     │   ports)     │
└──────────────┘     └─────────────────┘     └──────────────┘
```

**Benefits:**
- No open ports on VPS (firewall closes 80/443)
- Cloudflare handles DDoS, WAF, rate limiting
- SSO integration (Google Workspace, GitHub)
- Access policies per subdomain/path

**Setup:**

```yaml
services:
  cloudflared:
    image: cloudflare/cloudflared:latest
    restart: unless-stopped
    command: tunnel run
    environment:
      - TUNNEL_TOKEN=${CLOUDFLARE_TUNNEL_TOKEN}
```

Configure access rules in Cloudflare Zero Trust dashboard:
- `api.example.com` → public (no auth)
- `n8n.example.com` → team only (Google SSO)
- `grafana.example.com` → team only (Google SSO)

**Cost:** Free for up to 50 users.

### Tailscale + Caddy Together

The pragmatic setup for a small team:

| Traffic type | Via | Auth |
|-------------|-----|------|
| Public API | Caddy (ports 80/443) | API keys / JWT |
| Public website | Caddy (ports 80/443) | None |
| Admin tools | Tailscale (private) | Tailscale ACLs |
| Database | Tailscale (private) | Tailscale + PG auth |
| SSH | Tailscale (private) | Tailscale SSH |

Close port 22 on your firewall entirely. Use `tailscale ssh` instead.

---

## Phase: Growth

### Traefik for Docker-Native Routing

When you have 10+ Docker services, Caddy's static config becomes tedious. Traefik discovers services automatically via Docker labels:

```yaml
services:
  traefik:
    image: traefik:v3.2
    restart: unless-stopped
    command:
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--certificatesresolvers.letsencrypt.acme.email=you@example.com"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
      - "--certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - traefik_certs:/letsencrypt

  app:
    image: myapp:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.app.rule=Host(`api.example.com`)"
      - "traefik.http.routers.app.tls.certresolver=letsencrypt"
      - "traefik.http.services.app.loadbalancer.server.port=8000"
```

New services get HTTPS routing automatically by adding labels. No proxy config changes needed.

**When to switch from Caddy to Traefik:**
- 10+ services with frequent additions/removals
- Multiple Docker Compose stacks on the same host
- Need load balancing across service replicas
- You're running Docker Swarm

**When to stay with Caddy:**
- Fewer than 10 services
- Config rarely changes
- You value config simplicity over automation

### Rate Limiting

At Growth phase, add rate limiting at the proxy layer:

**Caddy rate limiting:**
```
api.example.com {
    rate_limit {
        zone api_limit {
            key    {remote_host}
            events 100
            window 1m
        }
    }
    reverse_proxy app:8000
}
```

**Traefik rate limiting:**
```yaml
labels:
  - "traefik.http.middlewares.ratelimit.ratelimit.average=100"
  - "traefik.http.middlewares.ratelimit.ratelimit.burst=50"
  - "traefik.http.middlewares.ratelimit.ratelimit.period=1m"
```

### Multi-Server Networking

When you split to multiple servers, private networking matters:

```
┌────────────────┐         ┌────────────────┐
│ Server 1: App  │◄──────►│ Server 2: Data │
│ Caddy/Traefik  │ Private │ PostgreSQL     │
│ App containers │ VLAN    │ Redis          │
│                │         │ Backups        │
└────────────────┘         └────────────────┘
```

Use your provider's private networking (Hetzner vSwitch, DigitalOcean VPC) — free, low-latency, no internet exposure for database traffic. Or use Tailscale between servers.

---

## Decision Matrix

```
Q: How many services do you proxy?
  1-5   → Caddy (static Caddyfile)
  5-10  → Caddy (still fine)
  10+   → Traefik (dynamic Docker labels)

Q: Who needs access to admin tools?
  Just you   → Tailscale
  Small team → Tailscale or Cloudflare Tunnel
  Customers  → Caddy/Traefik with auth

Q: Do you need DDoS protection?
  No       → Caddy direct
  Maybe    → Cloudflare DNS-only mode (free)
  Yes      → Cloudflare proxy mode (free) or Cloudflare Tunnel

Q: Do you have multiple servers?
  No  → Everything on one VPS behind Caddy
  Yes → Private VLAN + Tailscale between servers
```

---

## Sources

- [Caddy Documentation](https://caddyserver.com/docs/)
- [Traefik Documentation](https://doc.traefik.io/traefik/)
- [Tailscale — How it works](https://tailscale.com/blog/how-tailscale-works)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
- [Caddy vs Nginx vs Traefik in 2026](https://blog.projectdiscovery.io/caddy-vs-nginx-vs-traefik/)
- [Cloudflare Zero Trust — Free Plan](https://www.cloudflare.com/plans/zero-trust-services/)
