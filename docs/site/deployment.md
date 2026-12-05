# Podman Orchestration (:7729), Development & Test Isolation

TYYOJ mandates rootless **Podman** orchestration across production deployments, ephemeral Live IDE sandboxes, managed `cloudflared` tunnels, and test environments — with **zero Docker dependencies**.

> For step-by-step production server setup (sizing, secrets, reverse proxy TLS, remote judges, and backups), see the [Production Setup Guide](../PRODUCTION_SETUP.md).

---

## 1. Exposed Port `7729` Ingress

All platform web traffic is served behind a single unified HTTP entrypoint on **Port `7729`**:

| Environment | Ingress URL | Compose / Script | Database | Redis DB |
|---|---|---|---|---|
| Production (Podman) | `http://localhost:7729/` | `podman/podman-compose.prod.yml` / `scripts/deploy_prod_port7729.sh` | `tyyoj` | `0` |
| Local Live Dev | `http://localhost:7729/` | `scripts/deploy_port7729.sh` | `tyyoj` | `0` |
| Isolated CI / Tests | `http://127.0.0.1:17729/` | `podman/podman-compose.test.yml` / `scripts/run_isolated_tests.sh` | `tyyoj_test` | `1` |

> **Legacy Port `80` Deprecation:** `scripts/deploy_dev_port80.sh` now prints a migration notice and delegates automatically to `scripts/deploy_port7729.sh`.

---

## 2. Production Deployment via Podman Compose

Copy `tyyoj-infra/.env.production.example` to `.env.production`, populate strong secrets, and run the hardened production deploy script:

```bash
cd "$TYYOJ_ROOT/tyyoj-infra"
cp .env.production.example .env.production && chmod 600 .env.production
# On initial deploy, set secrets and INITIAL_OWNER_* credentials; after first bootstrap
# (`misc_config('initial_owner_bootstrapped') = 'true'`), INITIAL_OWNER_* are ignored and can be cleared:
./scripts/deploy_prod_port7729.sh
```

Or manage `podman/podman-compose.prod.yml` directly:

```bash
podman network exists tyyoj-net-prod || podman network create tyyoj-net-prod
cd "$TYYOJ_ROOT/tyyoj-infra/podman"
podman-compose --env-file ../.env.production -f podman-compose.prod.yml up -d --build
```

### Container Highlights
- **`nginx` (`tyyoj-nginx-prod`)**: Exposes `7729:7729`, preserves `$http_host`, enforces strict CSP (`script-src 'self'`), serves static `/static/`, `/docs/`, `/logo.webp`, and caches math SVG + Camo assets.
- **`tyyoj-backend-prod`**: Connects to internal PostgreSQL (`tyyoj_pg_data`) and Redis (`tyyoj_redis_data`), mounts persistent `tyyoj_problems_data:/var/problems`, `tyyoj_media_data:/var/lib/tyyoj/media`, `tyyoj_avatars_data:/var/lib/tyyoj/media/avatars`, and `tyyoj_cloudflared_data:/var/lib/tyyoj/cloudflared`. Runs with `TYYOJ_ENV=production`.
- **`tyyoj-ide-runner-prod`**: Dedicated unprivileged HTTP Live IDE sandbox (`port 8090`) on internal-only `tyyoj-ide-net` (`internal: true`, `cap_drop: [ALL]`, `no-new-privileges: true`, `/work` `tmpfs`), authenticated via `IDE_RUNNER_SECRET` with zero outbound network access.
- **`tyyoj-judge-prod`**: Runs isolated compilation/execution with POSIX `rlimit`/`prlimit`, process-group isolation, `/proc/<pid>/status` memory polling, `wait4` telemetry, and `problems_data:/var/problems:ro,Z` shared testcase storage.
- **`tyyoj-realtime-prod`, `tyyoj-media-prod` & `tyyoj-docs-prod`**: Stateless Node.js / static services sharing Redis `7.4` (`DB 0`) with `/health` exposing `environment: TYYOJ_ENV`.

---

## 3. Systemd Quadlet Auto-Start

All core units live under `tyyoj-infra/podman/systemd/` (`install_systemd_quadlet.sh`, `tyyoj.network`, `tyyoj-*.volume`, `tyyoj-postgres.container`, `tyyoj-redis.container`, `tyyoj-backend.container`, `tyyoj-judge.container`, `tyyoj-realtime.container`, `tyyoj-media.container`, `tyyoj-docs.container`, `tyyoj-nginx.container.in`):

```bash
cd "$TYYOJ_ROOT/tyyoj-infra/podman/systemd"
./install_systemd_quadlet.sh
systemctl --user start \
  tyyoj-postgres.service tyyoj-redis.service tyyoj-backend.service \
  tyyoj-judge.service tyyoj-realtime.service tyyoj-media.service \
  tyyoj-docs.service tyyoj-nginx.service
```

---

## 4. Strict Production Data Isolation for Tests

Automated verification suites **never** run against production data or `/var/*` production directories:

1. **Multi-layer Safety Guards (`test_all.sh` & `test_common.py`):**
   - Immediately aborts with exit code `1` if `TYYOJ_ENV=production` or `NODE_ENV=production`.
   - Immediately aborts if `TYYOJ_DATABASE_URL` / `DATABASE_URL` names any database other than `tyyoj_test`.
   - Probes `GET $TYYOJ_BASE_URL/api/health` and aborts if `environment == "production"`.
   - `tyyoj-backend` itself refuses startup if `TYYOJ_ENV=test` while `TYYOJ_DATABASE_URL` targets `/tyyoj`.
2. **Ephemeral Test Harness (`scripts/run_isolated_tests.sh`):**
   - Drops and recreates clean database `tyyoj_test`, flushes Redis DB `1` (`redis-cli -n 1 FLUSHDB`), allocates temporary directories under `/tmp/tyyoj_test_*`, binds isolated unprivileged Nginx on `:17729` (backend `:18000`, bridge `:19999`, realtime `:13000`, media `:18081`, test tunnel container `tyyoj-cloudflared-test`), executes all verification suites, and removes all ephemeral processes/databases/files on exit.
   - Podman full-container test stack is provided in `podman/podman-compose.test.yml` (`pg_test_data`, `redis_test_data`, `problems_test_data`, `media_test_data`, `cloudflared_test_data`).

---

## 5. Backups, Restore, Rebaseline & Local Development Startup

```bash
cd "$TYYOJ_ROOT/tyyoj-infra"
./scripts/deploy_port7729.sh                     # Start full dev stack on http://localhost:7729/
./scripts/backup_prod.sh                         # Create pg_dump -Fc + zstd volume backup + SHA256SUMS in ~/backups/tyyoj/
./scripts/restore_prod.sh <dir>                  # Verify SHA256SUMS and restore production DB + volumes
./scripts/rebaseline_sqlx_migrations.sh --yes    # Rebaseline legacy 001..018 DBs to 001_consolidated_schema.sql
./scripts/test_all.sh                            # Run zero-warning build gate + isolated verification suites
```

> **Upgrading Existing Databases (`001..018`):** Run `./scripts/rebaseline_sqlx_migrations.sh --yes` after backing up and before deploying the consolidated backend. See [Production Setup Guide — Rebaseline Legacy Databases](../PRODUCTION_SETUP.md#rebaseline-legacy-databases).
