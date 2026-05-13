# Homelab

Proxmox runs on a PC in my closet and hosts the following services:

- VPN exit node
- AdGuard (DNS ad blocking)
- Glance (admin panel for the server)
- Immich (photo backup for my phone)
- Jellyfin (movie streaming service)
- OpenClaw (local AI assistant)
- SearXNG (private self-hosted search engine)
- Vaultwarden (self-hosted password manager)

I also have 2 Oracle VPS nodes that host exit points for my VPN.
They are based in Switzerland and Australia.

A Tailscale mesh VPN connects all services together and serves the exit nodes.
Relevant services are exposed to the internet via Cloudflare Tunnels.

## Server Specs

- Intel i5 4690
- 24 GB DDR3 RAM
- Nvidia GTX 980 GPU
- 256 GB SSD (boot drive)
- 2x 1 TB HDDs in RAID1

The homelab is always being expanded, so I will keep this updated accordingly.
This is my biggest and most used project.

**Date:** 2024 - Present
