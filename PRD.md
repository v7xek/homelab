# homelab: product requirements

| | |
|:--|:--|
| **status** | draft |
| **owner** | vivek dhamale ([@v7xek](https://github.com/v7xek)) |
| **updated** | 2026-12-02 |

## 1. summary

homelab is my personal infrastructure, described in code: services run in docker compose, private access goes over tailscale, public services are published through cloudflare tunnels without opening router ports, and prometheus and grafana watch everything. one bootstrap script turns a fresh ubuntu machine into the full setup.

## 2. problem

self-hosting usually grows as a pile of manual changes nobody can reproduce. when the machine dies, the setup dies with it.

## 3. goals

- full rebuild from the repo
- zero inbound ports open on the router

## 4. non-goals

- kubernetes
- multi-node clustering in v1

## 5. users

- me
- anyone building a reproducible home server

## 6. user stories

- as the owner, i want to rebuild the server from scratch in under an hour
- as the owner, i want to reach admin tools from anywhere without exposing them publicly

## 7. functional requirements

| id | requirement | priority |
|:--|:--|:--|
| FR-01 | bootstrap script | P0 |
| FR-02 | compose stack | P0 |
| FR-03 | tunnels | P0 |
| FR-04 | monitoring | P1 |
| FR-05 | backups | P1 |
| FR-06 | alert routing to phone | P2 |

<sub>P0 = needed for the first usable version · P1 = next · P2 = later</sub>

## 8. non-functional requirements

| id | requirement |
|:--|:--|
| NFR-01 | secrets in an encrypted file or a secret manager, never committed |
| NFR-02 | idempotent bootstrap |

## 9. success metrics

- rebuild time
- uptime
- open inbound ports: zero

## 10. milestones

| milestone | scope |
|:--|:--|
| m1, base | bootstrap, docker |
| m2, access | tailscale, tunnels |
| m3, observe | prometheus, grafana |
| m4, safety | backups, alerts |

## 11. risks

| risk | mitigation |
|:--|:--|
| committing secrets | pre-commit secret scanning and .gitignore templates |

## 12. open questions

- ansible, or keep a plain shell bootstrap?
