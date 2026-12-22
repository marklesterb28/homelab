# homelab

A small production environment I run at home, managed as code. I design the
architecture, direct AI coding agents to build it, review every change, and
operate it day to day.

![Homelab network map](homelab.svg)

The same map is live on [buenaobra.net](https://buenaobra.net/#lab): every
2 minutes the lab pushes a status snapshot, and each VM lights up green, amber
or red, with the Proxmox host's CPU and memory.

## What runs where

- **Proxmox VE host**, one VM per role, Docker Compose inside each:
  - **dns**: AdGuard Home for name resolution and ad blocking
  - **caddy**: the front door, Traefik as the reverse proxy with one wildcard
    certificate (Let's Encrypt over DNS-01) and forward auth
  - **hub**: Forgejo (git), Pocket ID (passkeys, OIDC), Tinyauth, Homepage,
    Gatus, ntfy, Beszel, Renovate, the Ansible control node, Basic Memory
    (shared notes for my AI coding agents, published through a Cloudflare
    Tunnel with Cloudflare Access in front) and the live map's status feed
  - **vault**: Vaultwarden, reachable only over Tailscale
  - **ops**: OpenBao, where every API token lives; scripts and apps read
    them with narrow, short-lived AppRole logins
  - **auto**: n8n for one-button upkeep jobs, and the Forgejo Actions runner
- **Windows desktop**: Jellyfin, Navidrome and qBittorrent as native apps,
  plus WSL2 for Android builds and Piper text-to-speech

## How it's put together

- **Nothing is port-forwarded.** At home, AdGuard answers the service names
  with the reverse proxy's address. Away from home, my devices join a
  Tailscale mesh and the same `https://` names work. The only public entry
  point at home is one service behind Cloudflare Access, reached through an
  outbound Cloudflare Tunnel; the resume site itself runs on Cloudflare Pages.
- **One passkey for everything.** Admin UIs sit behind Pocket ID: Traefik asks
  Tinyauth on every request, and apps with their own OIDC support (Gatus,
  Forgejo, Beszel, Proxmox) sign in with Pocket ID directly.
- **Least privilege on the mesh.** Tailscale grants allow only what's needed,
  and the policy's tests block any change that would open more.
- **Tokens in a vault.** API tokens live in OpenBao, never in plain files.
  The live map, for example, uses a read-only Proxmox token that its script
  fetches with a login bound to one machine and valid for 15 minutes.
- **Everything as code.** Compose files, the Traefik routes and Ansible
  playbooks live in a private repo on Forgejo. Ansible secrets sit in Ansible
  Vault, never in plain text.

## Keeping it running

- **Ansible**: configuration, secrets from Vault, and a monthly patch run
  that updates one VM at a time and reboots only where needed
- **unattended-upgrades**: daily security updates on every VM
- **Renovate**: every image version is pinned; it opens update pull requests
  daily, patch updates merge on their own and major versions wait for approval
- **Gatus + Beszel**: uptime checks and metrics
- **ntfy**: alerts to my phone, including Proxmox's own
- **Healthchecks.io**: an off-site heartbeat that alerts me if the hub goes
  quiet
- **n8n**: routine upkeep jobs, with no AI model involved

## About this repo

This is the public overview. The real configuration lives in a private
repository, because a homelab's config is a map of how to attack it. The
map is generated from code; the same file is shown on
[buenaobra.net](https://buenaobra.net/#lab).
