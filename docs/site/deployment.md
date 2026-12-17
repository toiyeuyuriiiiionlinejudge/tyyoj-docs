# Podman Orchestration (:7729) & Deployment Topology

> One-line install over HTTPS:
> `curl -fsSL https://raw.githubusercontent.com/toiyeuyuriiiiionlinejudge/tyyoj-installer/main/install.sh | bash`

TYYOJ mandates rootless **Podman** orchestration across production deployments, ephemeral Live IDE sandboxes, and managed `cloudflared` tunnels — with **zero Docker dependencies**.

> For step-by-step production server setup (`.env.production`, custom branding, SEO, and backups), see the [Production Setup Guide](../PRODUCTION_SETUP.md) and [`.env.production`, Branding & SEO](env-branding-seo.md).

---

## 1. Exposed Port `7729` Ingress

All platform web traffic is served behind a single unified HTTP entrypoint on **Port `7729`**:

| Environment | Ingress URL | Compose / Script | Database | Redis DB |
|---|---|---|---|---|
| Product Prebuilt (Podman) | `http://127.0.0.1:${TYYOJ_HTTP_PORT:-7729}/` | `podman-compose.prebuilt.yml` / `scripts/deploy_prebuilt.sh` (`tyyoj`) | `tyyoj` | `0` |
| Production (Source Build) | `http://localhost:7729/` | `podman/podman-compose.prod.yml` / `scripts/deploy_prod_port7729.sh` (`tyyoj-infra`) | `tyyoj` | `0` |
| Local Live Dev | `http://localhost:7729/` | `scripts/deploy_port7729.sh` | `tyyoj` | `0` |
| Unit Tests | `http://127.0.0.1:17729/` | `cargo test` & `npm test` | `tyyoj_test` | `1` |

> **Product vs. Source:** Use `tyyoj` (`./scripts/deploy_prebuilt.sh`) for fast zero-Rust server deployments. For compiling Rust from source and running the isolated `:17729` unit tests harness, see [**`tyyoj-docs-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src).

---

## 2. Production Deployment via Podman Compose

Follow the [production guide](../PRODUCTION_SETUP.md) as the deployment user. Create `.env.production` once. The script checks configuration, builds the frontend, prepares networks and volumes, then migrates and seeds before starting ingress. Running `podman-compose up` directly omits the script's bootstrap steps.

### Container Highlights
- **`nginx` (`tyyoj-nginx-prod`)**: Exposes `127.0.0.1:${TYYOJ_HTTP_PORT:-7729}:7729`, enforces strict CSP (`script-src 'self'`), serves pre-compressed static `.gz` assets under `/assets/` (`gzip_static on`), `/docs/`, and proxies HTML SSR, `/branding/`, `/robots.txt`, `/sitemap.xml`, `/site.webmanifest`, and `/api/` cleanly to `backend_api`.
- **`tyyoj-backend-prod`**: Connects to internal PostgreSQL (`tyyoj_pg_data`) and Redis (`tyyoj_redis_data`), serves Brotli/Gzip-compressed responses, injects anonymous public catalog payloads (`<script id="tyyoj-ssr-data" type="application/json">`) and Vite manifest preloads, caches public catalog queries in Redis with write-through invalidation, mounts persistent `tyyoj_problems_data:/var/problems`, `tyyoj_media_data:/var/lib/tyyoj/media`, `tyyoj_avatars_data:/var/lib/tyyoj/media/avatars`, and `tyyoj_cloudflared_data:/var/lib/tyyoj/cloudflared`. Runs with `TYYOJ_ENV=production`.
- **`tyyoj-ide-runner-<name>` (1-to-1 Managed Containers)**: Dynamically created via Admin -> Judges & IDE Runners (`0` seeded on fresh install). Each container runs an unprivileged HTTP Live IDE sandbox (`port 8090`) on internal-only `tyyoj-ide-net` (`internal: true`, `cap_drop: [ALL]`, `no-new-privileges: true`, `/work` `tmpfs`) with per-container CPU/RAM/PIDs/concurrency limits and least-loaded + round-robin load balancing with automatic failover.
- **`tyyoj-judge-<name>` (1-to-1 Managed Containers)**: Dynamically provisioned per judge via Admin -> Judges & IDE Runners (`0` seeded on fresh install), running isolated compilation/execution with POSIX `rlimit`/`prlimit`, `wait4` telemetry, custom CPU/RAM/PIDs limits, and shared read-only `problems_data:/var/problems:ro` storage. Upgraded and reconciled automatically by `tyyoj-backend` without container loss during `./update.sh`.
- `tyyoj-realtime-prod` and `tyyoj-media-prod` run Node.js. `tyyoj-docs-prod` serves static files with Nginx. Ingress serves `/docs/` from the read-only `tyyoj-docs/docs` mount.

---

## 3. Systemd and Compose

Use the [tyyoj-stack service](../operations/auto-startup.md) in `prod` mode after the first deployment. Standalone Quadlets lack the IDE runner and share ports with Compose. Run one orchestrator per host.

---

## 4. Schema & Verification Policy

Fresh installations run a single consolidated schema migration (`001_initial_schema.sql`) and seed the initial `owner` account and baseline languages automatically.

For automated verification:
- Rust suites (`cargo test`, `cargo clippy --all-targets --all-features -- -D warnings`, `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps`) validate shared types, branding/SEO SSR, permissions, and sandboxing.
- Frontend suites (`npx tsc --noEmit`, `npx eslint . --max-warnings=0`, `npm test`, `npm run build`) validate TypeScript safety, zero-CDN offline bundling, and UI components.

Use `./scripts/deploy_prebuilt.sh` (or `./update.sh` after `git pull`) in `tyyoj` for prebuilt installations, or `./scripts/deploy_prod_port7729.sh` (and `./update.sh` in `tyyoj-src`) when building from source. Read [Production Setup](../PRODUCTION_SETUP.md) before restoring backups.
