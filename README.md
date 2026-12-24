# managed-claude

Claude Code runs in a container that cannot reach the internet on its own.
Everything goes through two Squid proxies: one on the laptop (allowlist), one on a bastion (static exit IP, per-person certificate).

## How it works

```
 Laptop                                                   Bastion (AWS, static IP)
 ┌───────────────────────────────────────────┐           ┌──────────────────────────┐
 │                                           │           │                          │
 │  ./workspace (your files)                 │           │  step-ca :8443           │
 │       │                                   │           │  issues 24 h certificate │
 │       ▼                                   │           │  after Google sign-in    │
 │  ┌──────────┐ claude-net ┌──────────────┐ │  TLS 443  │                          │
 │  │  claude  │ (no way    │   gateway    │─┼──────────►│  Squid :443              │──► internet
 │  │  Claude  │──out)─────►│  Squid       │ │ + client  │  checks certificate,     │    (as the
 │  │  Code    │            │  allowlist   │ │   cert    │  logs who and where      │    static IP)
 │  └──────────┘            └──────────────┘ │           │                          │
 └───────────────────────────────────────────┘           └──────────────────────────┘
```

```
 claude ──► laptop Squid: domain in allowlist.txt?
              ├─ no  ──► 403 blocked
              └─ yes ──► bastion Squid: valid certificate?
                           ├─ no  ──► TLS refused
                           └─ yes ──► connect, logged as you@cleavis.eu
```

## Commands

```bash
# once a day: Google sign-in, get a 24 h certificate for the gateway
step ca certificate me gateway/certs/client.crt gateway/certs/client.key \
  --ca-url https://bastion.cleavis.eu:8443 --root ca.crt --provisioner google -f
docker compose restart gateway

docker compose up -d --build              # start
docker compose exec -it claude claude     # open Claude (first time: log in)
docker compose logs -f gateway            # see what is allowed / blocked
docker compose down                       # stop
```

`ca.crt` is the CA's public certificate, from `https://bastion.cleavis.eu:8443/roots.pem`. Put a copy in `gateway/certs/ca.crt` too.

Your project files go in `./workspace` (it is `/workspace` inside the container).

## Allowlist

`gateway/allowlist.txt` lists the only domains the container can reach:

```
.anthropic.com    Claude API
.claude.ai        login
.claude.com       login
```

A leading dot also covers subdomains. To allow another domain, add a line and run:

```bash
docker compose restart gateway
```
