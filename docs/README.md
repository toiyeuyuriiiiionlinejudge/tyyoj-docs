# Toi Yêu Yuri Online Judge (`TYYOJ`) — Product Documentation

Welcome to the official **Prebuilt Product Documentation (`/docs/`)** for **Toi Yêu Yuri Online Judge (`TYYOJ`)**.

> **[!TIP]** **Building everything from source instead?** Follow [**`tyyoj-docs-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src) alongside [**`tyyoj-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-src) for Rust workspace compilation and container packaging.

This edition guides operators deploying the lightweight [**Product repository (`toiyeuyuriiiiionlinejudge/tyyoj`)**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj) using the **Hybrid Prebuilt Architecture**:

### One-Line All-in-One Installer (`curl`)

```bash
curl -fsSL https://raw.githubusercontent.com/toiyeuyuriiiiionlinejudge/tyyoj-installer/main/install.sh | bash
```

---

## Hybrid Prebuilt Highlights

- **Prebuilt Rust Core (GHCR — Zero Cargo on Server)**: Pulls prebuilt Linux `x86_64` OCI images from GitHub Container Registry (`ghcr.io/toiyeuyuriiiiionlinejudge/tyyoj-backend`, `tyyoj-judge`, `tyyoj-ide-runner`) compiled by GitHub Actions in `tyyoj-src`. **Rust / `cargo` / `rustc` are NOT required on your production host.**
- **Local `npm` & Static Builds**: Fetches only lightweight repositories via **HTTPS** (`tyyoj-frontend`, `tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`) and builds the React 19 Vite SPA + Node services locally.
- **Rootless Podman, Safe Updates & Least-Privilege Backup**: Runs 10 hardened Podman containers (`postgres`, `redis`, `tyyoj-backend`, `tyyoj-judge`, `tyyoj-ide-runner`, `tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`, `nginx`, and read-only daily `tyyoj-backup-prod` at `03:00 UTC+7` with `7`-day retention), customizable 2-line Navbar branding, and one-command `./update.sh` upgrades (non-destructive `.env.production` merge, pre-migration backup, health verification, and `podman image prune -f`).
- **Zero External CDNs**: 100% locally bundled frontend fonts, CodeMirror 6, KaTeX / lazy-loaded MathJax SVG typesetting, and Docsify documentation assets.

---

## Quick Navigation

- [Prebuilt Product Setup Guide](PRODUCTION_SETUP.md)
- [`.env.production` Reference, Branding & SEO](site/env-branding-seo.md)
- [Full-System Auto-Startup & Reboot Recovery](operations/auto-startup.md)
- [Podman Orchestration & Configurable Ports](site/deployment.md)
- [System Architecture & `{type}id` Schema](site/architecture.md)
- [Cloudflared Tunnel (Web UI)](site/cloudflared.md)

---

## Lineage and Acknowledgements

TYYOJ is proudly inspired by and evolved from the heritage of **VNOI Online Judge** and the open-source **DMOJ** ecosystem. See [Credits & Lineage](about/CREDITS.md) for full attribution.
