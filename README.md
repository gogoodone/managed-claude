# managed-claude

Claude Code runs in a container that cannot reach the internet on its own.
Everything goes through a gateway that lets out only allowed domains.

## How it works

```
 Mac
 ┌─────────────────────────────────────────────────┐
 │                                                 │
 │   ./workspace  (your files)                     │
 │        │                                        │
 │        │ shared folder                          │
 │        ▼                                        │
 │  ┌─────────────┐   claude-net    ┌─────────┐    │
 │  │   claude    │  (no way out)   │ gateway │────┼──► internet
 │  │ Claude Code │────────────────►│  Squid  │    │    (allowed domains only)
 │  └─────────────┘                 └─────────┘    │
 │                                                 │
 └─────────────────────────────────────────────────┘
```

```
 claude  ──►  gateway  ──►  allowlist.txt has the domain?
                              ├─ yes ──► connect
                              └─ no  ──► 403 blocked
```

## Commands

```bash
docker compose up -d --build              # start
docker compose exec -it claude claude     # open Claude (first time: log in)
docker compose logs -f gateway            # see what is allowed / blocked
docker compose down                       # stop
```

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
