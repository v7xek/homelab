# homelab: architecture

## overview

```text
  internet
     |
  [ cloudflare ] dns, tls, tunnels, access policies
     |  (no open router ports)
  [ cloudflared ]
     |
  [ docker compose stack ]
    nginx | apps | prometheus | grafana | backups
     |
  [ tailscale ] private admin access from anywhere (rdp, ssh)
```

## components

| component | responsibility |
|:--|:--|
| **bootstrap** | host setup |
| **stack** | compose services |
| **edge** | cloudflare tunnels |
| **mesh** | tailscale |
| **observability** | metrics and alerts |

## data flow

1. run bootstrap
2. bring up compose stack
3. tunnels publish public services
4. tailscale exposes admin privately
5. monitoring watches all

## design decisions

### tunnels over port forwarding

- **why:** no attack surface on the home ip
- **considered:** open ports with a reverse proxy
