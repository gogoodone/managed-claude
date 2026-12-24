# claude-workplace

Claude Code in a container whose only way out is an allowlisting gateway.

```
workplace (Claude Code) --claude-net (internal, no route out)--> gateway (Squid) --egress--> internet
```

- `claude-net` is a Docker `internal` network: no default route, no external DNS. Tools that ignore the proxy fail.
- `gateway` forwards only domains in `gateway/allowlist.txt`. HTTPS passes as CONNECT tunnels, nothing is decrypted.
- Claude login lives in the `claude-config` volume, not on the host filesystem.
- `./workspace` on the host is `/workspace` in the container.

## Run

```bash
docker compose up -d --build
docker compose exec -it workplace claude
```

Watch what Claude reaches and what is denied:

```bash
docker compose logs -f gateway
```

Allow a domain: add it to `gateway/allowlist.txt`, then `docker compose restart gateway`.
