# Homelab — Proxmox VE

![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?logo=proxmox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?logo=wireguard&logoColor=white)
![Nginx Proxy Manager](https://img.shields.io/badge/Nginx_Proxy_Manager-F15833?logo=nginxproxymanager&logoColor=white)
![Pi-hole](https://img.shields.io/badge/Pi--hole-96060C?logo=pihole&logoColor=white)

A single-node Proxmox VE server that I run and maintain. It hosts my self-hosted services and the production deployments of my own web applications, each isolated in its own LXC container, with remote access through WireGuard only.

## Hardware

| Component | Detail |
|---|---|
| **Board** | Dual-socket Intel X99 |
| **CPU** | 2 × Intel Xeon E5-2680 v3, 24 cores and 48 threads in total |
| **RAM** | 256 GB DDR4 (8 × 32 GB) |
| **Storage** | 256 GB NVMe for the system and 1 TB Samsung NVMe for data |
| **GPU** | NVIDIA GT 610, display output only. The local LLM runs on CPU |

## Architecture

```mermaid
flowchart TB
    Internet((Internet))
    Admin[Laptop<br/>WireGuard client]

    subgraph PVE["Proxmox VE host — LXC containers"]
        WG[WireGuard<br/>VPN gateway]
        NPM[Nginx Proxy Manager<br/>reverse proxy + TLS]
        DNS[Pi-hole<br/>DNS + ad blocking]
        VW[Vaultwarden<br/>password manager]
        HOM[Homarr<br/>dashboard]
        IMM[Immich<br/>photo library]
        BOT[Telegram monitor bot]
        subgraph AI["Local AI"]
            LLM[Ollama<br/>Qwen3 30B, CPU only]
        end
        subgraph Apps["Web hosting"]
            TAM[Támesis<br/>Next.js + Postgres in Docker]
            INM[Inmogest CRM<br/>Next.js + SQLite, systemd]
            PRIV[Private apps]
        end
        GAME[Game server]
    end

    Admin -- encrypted tunnel --> WG
    Internet -- HTTPS --> NPM
    NPM --> TAM & INM & VW & IMM
    PRIV -- local API --> LLM
    WG -. admin access .-> PVE
    BOT -- Proxmox API, read-only --> PVE
    BOT -- wg show --> WG
```

| Service | Role |
|---|---|
| **WireGuard** | Only way to reach the management plane from outside |
| **Nginx Proxy Manager** | Reverse proxy and TLS termination for the public apps |
| **Pi-hole** | Network DNS and ad blocking |
| **Vaultwarden** | Self-hosted Bitwarden-compatible password manager |
| **Homarr** | Service dashboard |
| **Immich** | Self-hosted photo and video backup |
| **Ollama + Qwen3 30B** | Local LLM for my own apps (`qwen3:30b-a3b`, mixture of experts, 30B total parameters). Runs on CPU and listens on loopback only |
| **Telegram monitor bot** | Metrics on demand, alerts when a service or container goes down — [code](telegram-monitor-bot/) |
| **[Támesis](https://thamesis.gabriel-huertas.com)** | Agency site + multi-tenant SaaS; Docker Compose, versioned deploys with automatic `pg_dump` before migrations and one-command rollback |
| **Inmogest CRM** | Built locally, shipped with rsync, run as a dedicated system user under systemd |

## Practices

- **One service per LXC container**: isolation, independent snapshots and restarts, small attack surface.
- **No exposed management**: Proxmox UI and SSH are reachable only through the VPN.
- **Least privilege for automation**: the monitoring bot uses a read-only API token and a dedicated SSH key, never the root password.
- **Hardened systemd units** (`NoNewPrivileges`, `ProtectSystem=strict`, `PrivateTmp`).
- **Secrets outside the code**: environment files with `chmod 600`, never committed.
- **Safe deploys**: database backup before every migration, versioned images, rollback to any tag.

## Notes

- [WireGuard: reaching a remote LAN that overlaps your local subnet](docs/wireguard-subnet-overlap.md)
- [Ollama on a dual-socket server: from 0.15 to 10.7 tokens/s](docs/ollama-numa-pinning.md)
