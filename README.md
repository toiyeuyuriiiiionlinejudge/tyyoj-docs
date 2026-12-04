# tyyoj-docs

Dedicated Offline Technical Documentation Portal for **Toi Yêu Yuri Online Judge (`TYYOJ` / `toiyeuyuriiiiionlinejudge`)**.

- **Portal URL**: Served locally behind Nginx at `http://localhost:7729/docs/` and behind Cloudflare Tunnel / TLS at `https://your-domain.example/docs/`.
- **Zero External CDNs**: Docsify core scripts, themes, and all PrismJS language grammars are bundled locally under `docs/vendor/`.
- **Bilingual Coverage (`en` + `vi`)**: Full parity across English (`docs/`) and Vietnamese (`docs/vi/`), covering system architecture, Redis-first caching, consolidated SQLx PostgreSQL schema (`001_consolidated_schema.sql`), numeric problem difficulty ratings (`0..=4000`), Podman Port `7729` deployment, Owner Cloudflared Tunnel provisioning, and isolated CI verification.
