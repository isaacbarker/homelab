# homelab
 
Docker Compose stacks for my self-hosted services. Each directory is one stack.
 
## Nodes
 
| Node | Machine | Stacks |
|---|---|---|
| Neutron | Mac mini (M1, 8 GB) | traefik, cloudflared, backrest, forgejo, zot, couchdb, openwebui, nolag-web, nolag-discord, walter |
| Higgs | Raspberry Pi 5 | traefik, technitium (`dns-02`), authentik, backrest |
| Muon | Raspberry Pi 4 Model B | traefik, technitium (`dns-01`), backrest |
 
Every node runs its own Traefik and Backrest, and DNS runs on both Pis.
 
## Services
 
### Infrastructure
 
| Stack | What it does | Address |
|---|---|---|
| [traefik](traefik/) | Reverse proxy and TLS certificates | `traefik-<host>.local.isaacbarker.net` |
| [technitium](technitium/) | DNS server | `dns-<host>.local.isaacbarker.net` |
| [cloudflared](cloudflared/) | Cloudflare Tunnel for public access | n/a |
| [authentik](authentik/) | Single sign-on and identity provider | `auth.local.isaacbarker.net` |
| [komodo](komodo/) | Container and stack management | `komodo.local.isaacbarker.net` |
| [backrest](backrest/) | Backups with restic, plus a restic REST server | `backrest-<host>.local.isaacbarker.net`, `restic-<host>.local.isaacbarker.net` |
 
### Development
 
| Stack | What it does | Address |
|---|---|---|
| [forgejo](forgejo/) | Git hosting (SSH on port 2222) | `forge.local.isaacbarker.net` |
| [zot](zot/) | Container registry with OIDC login through Authentik | `registry.local.isaacbarker.net` |
 
### Apps
 
| Stack | What it does | Address |
|---|---|---|
| [openwebui](openwebui/) | Chat interface for Ollama | `ai.local.isaacbarker.net` |
| [couchdb](couchdb/) | CouchDB database | `couchdb.local.isaacbarker.net` |
| [nolag-web](nolag-web/) | NoLag web app | via Cloudflare Tunnel |
| [nolag-discord](nolag-discord/) | NoLag Discord bot and `yt-cipher` | `yt-cipher.local.isaacbarker.net` |
| [walter](walter/) | Web backend for [WALTER](https://github.com/isaacbarker/walter), an automatic plant watering robot | via Cloudflare Tunnel, host port 5678 |
 
## How it fits together
 
- **Internal services** sit on the shared `proxy` network. Traefik routes to them by hostname and gets certificates from Let's Encrypt using a Cloudflare DNS challenge.
- **Public services** join the `cloudflared` network and are reached through a Cloudflare Tunnel.
- **Custom images** (`nolag-web`, `nolag-discord`, `walter`) are pulled from the self-hosted registry.
- **Persistent data** mostly lives in `/opt/docker/<stack>/`, which Backrest mounts read-only. Some stacks use named volumes instead.
 
## Setup
 
### Requirements
 
- Docker with the Compose plugin
- A domain managed by Cloudflare, with an API token for DNS changes
- A Cloudflare Tunnel token (for public services)
- Ollama (for Open WebUI)
 
### 1. Create the shared networks
 
Every node needs `proxy`. Only Neutron needs `nolag`.
 
```sh
docker network create proxy
docker network create nolag
```
 
The `cloudflared` network is created by the `cloudflared` stack.
 
### 2. Add environment files
 
Secrets are not committed (`*.env` is ignored). Set these for each stack, in Komodo or in a `.env` file in the stack directory.
 
| Stack | Variables |
|---|---|
| traefik | `CF_DNS_API_TOKEN`, `TRAEFIK_DASHBOARD_CREDENTIALS`, `DESIGNATOR` |
| technitium | `DESIGNATOR`, `DNS_WEB_PWD` |
| backrest | `DESIGNATOR` |
| cloudflared | `CLOUDFLARE_TUNNEL_TOKEN` |
| authentik | `PG_PASS`, `AUTHENTIK_SECRET_KEY` |
| komodo | `KOMODO_DATABASE_USERNAME`, `KOMODO_DATABASE_PASSWORD`, `COMPOSE_KOMODO_BACKUPS_PATH` |
| zot | `ZOT_OIDC_JSON` |
| couchdb | `COUCHDB_USERNAME`, `COUCHDB_PASSWORD` |
| openwebui | `WEBUI_SECRET_KEY` |
 
Komodo also needs `core.env` and `periphery.env`. The `nolag-web`, `nolag-discord` and `walter` stacks each read their own `.env`.
 
`DESIGNATOR` is a short name for the host, used to give per-host services unique addresses.
 
### 3. Deploy the stacks
 
Stacks are deployed with Komodo from this repository. On each node, deploy `traefik` first (and `cloudflared` on Neutron), then the rest.
 
The `zot` registry must be running, with the custom images pushed to it, before deploying `nolag-web`, `nolag-discord` or `walter`.
 
