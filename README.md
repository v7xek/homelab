<div align="center">

# homelab

**my self-hosted infrastructure as code: tailscale, cloudflare tunnels, docker, monitoring**

![status](https://img.shields.io/badge/status-planning-e0af68?style=flat-square) ![next](https://img.shields.io/badge/next-m1-7aa2f7?style=flat-square) ![license](https://img.shields.io/badge/license-mit-9ece6a?style=flat-square)

</div>

## the idea

homelab is my personal infrastructure, described in code: services run in docker compose, private access goes over tailscale, public services are published through cloudflare tunnels without opening router ports, and prometheus and grafana watch everything. one bootstrap script turns a fresh ubuntu machine into the full setup.

## the problem

self-hosting usually grows as a pile of manual changes nobody can reproduce. when the machine dies, the setup dies with it.

## why build it

- rebuild everything on new hardware with one script
- no open ports: tunnels and a mesh vpn instead
- practical ops experience with real services

## how it works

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

## features

- bootstrap script for a fresh ubuntu host
- docker compose service definitions
- cloudflare tunnel config per public service
- tailscale for private access, including rdp and ssh
- prometheus, grafana, alerting
- automated encrypted backups
- secrets kept out of git

## stack

`docker compose` `tailscale` `cloudflare tunnels` `nginx` `prometheus` `grafana`

## roadmap

- [ ] **m1, base**: bootstrap, docker
- [ ] **m2, access**: tailscale, tunnels
- [ ] **m3, observe**: prometheus, grafana
- [ ] **m4, safety**: backups, alerts

## docs

| document | what's inside |
|:--|:--|
| [PRD.md](PRD.md) | goals, users, requirements, metrics, milestones, risks |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | components, data flow, design decisions |

---

<sub>by [v7xek](https://github.com/v7xek) · mit license</sub>
