# Production Setup (Prebuilt Product) — Toi Yêu Yuri Online Judge (`TYYOJ`)

> **[!NOTE]** **Distribution Model:** This guide covers installing **TYYOJ** via the lightweight Product repository ([**`toiyeuyuriiiiionlinejudge/tyyoj`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj)): **prebuilt Rust OCI images from GHCR + local `npm` frontend/Node builds**.
> **Rust / Cargo / `rustc` are NOT required on the target server.**
> If you want to compile Rust from source, see [**`tyyoj-docs-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src) and [**`tyyoj-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-src).

### Quickest Method — 1-Line All-in-One `curl` Installer

```bash
curl -fsSL https://raw.githubusercontent.com/toiyeuyuriiiiionlinejudge/tyyoj-installer/main/install.sh | bash
```

Supports interactive `/dev/tty` prompts + opening `.env.production` in `nano`, or unattended CLI flags (`--domain oj.example.com --port 7729 --no-edit`). Prebuilt installations automatically track `:latest` images from each component repo. See [`.env.production`, Branding & SEO Guide](site/env-branding-seo.md) for all variables.

---

## Table of Contents

1. [Prerequisites & Kernel Preparation](#1-prerequisites--kernel-preparation)
2. [Rootless Podman, Node.js & Podman Compose](#2-rootless-podman-nodejs--podman-compose)
3. [Clone Product Repo, Configure `.env.production` & Deploy](#3-clone-configure--deploy-prebuilt)
4. [Verify Health, Docs & Dynamic Judge Readiness](#4-verify-health-docs--containers)
5. [Upgrading to New Prebuilt Rust Releases](#5-upgrading-prebuilt-releases)
6. [Automated Backups, Restore Verification & Clean Reset](#6-backups-restore--clean-reset)

---

<a id="1-prerequisites--kernel-preparation"></a>

## 1. Prerequisites & Kernel Preparation

- **OS:** Linux `x86_64` with kernel `>= 5.15` and **cgroup v2** active (`mount | grep cgroup2`)
- **Required tools:** `podman` (`>= 4.9`), `podman-compose` (`>= 1.3`, recommended `1.6.0`), **Node.js `>= 20 LTS`** (recommended `v24.24.0 LTS`) + `npm`, `git`, `python3`, `curl`, `openssl`, `jq`, `zstd`, `util-linux` (`flock`)
- **NOT required:** Rust, `rustup`, `cargo`, or `rustc`

| Tier | vCPU | RAM | Disk | Recommended for |
|------|------|-----|------|-----------------|
| Minimal | 2 | 4 GB | 30 GB | Personal / small contest |
| Standard | 4 | 8 GB | 60 GB | Production contest judge (up to ~500 concurrent users) |
| Large | 8 | 16 GB | 150 GB | Multi-contest, high load |

> **[!IMPORTANT]** Never expose PostgreSQL (`5432`) or Redis (`6379`) on the host firewall in production; `podman-compose.prebuilt.yml` keeps both strictly internal to `tyyoj-net-prod`.

---

<a id="2-rootless-podman-nodejs--podman-compose"></a>

## 2. Rootless Podman, Node.js & Podman Compose

Install system packages (Debian/Ubuntu):

```bash
sudo apt-get update && sudo apt-get install -y \
  podman podman-compose postgresql-client zstd curl git jq openssl python3 xz-utils ca-certificates util-linux
```

Enable lingering, verify `subuid`/`subgid` ranges, and start the rootless Podman socket:

```bash
sudo loginctl enable-linger "$USER"
grep "^$USER:" /etc/subuid
grep "^$USER:" /etc/subgid
systemctl --user enable --now podman.socket
ls -la "/run/user/$(id -u)/podman/podman.sock"
```

If system `nodejs` is older than `20` or missing, install Node.js v24.24.0 LTS cleanly in user space (with SHA-256 verification):

```bash
mkdir -p "$HOME/.local/opt"
cd "$HOME/.local/opt"
archive=node-v24.24.0-linux-x64.tar.xz
curl -fSLO "https://nodejs.org/dist/v24.24.0/$archive"
echo "e18f625c59096773a08eabc889e41a9b44a265478ca3ad36441b66f8216dde17  $archive" | sha256sum -c -
tar -xJf "$archive" && rm -f "$archive"
export PATH="$HOME/.local/opt/node-v24.24.0-linux-x64/bin:$PATH"
node -v && npm -v
```

On Debian 13 (which ships `podman-compose 1.3.0`), install `podman-compose 1.6.0` in a user virtual environment:

```bash
python3 -m venv "$HOME/.local/opt/compose"
"$HOME/.local/opt/compose/bin/pip" install podman-compose==1.6.0
export PATH="$HOME/.local/opt/compose/bin:$PATH"
podman-compose --version
```

Configure container search registries once if not already present:

```bash
mkdir -p ~/.config/containers
test ! -e ~/.config/containers/registries.conf && cat > ~/.config/containers/registries.conf <<'EOF'
unqualified-search-registries = ["docker.io", "ghcr.io"]
EOF
```

---

<a id="3-clone-configure--deploy-prebuilt"></a>

## 3. Clone Product Repo (`tyyoj`), Configure & Deploy (HTTPS Only)

Clone the lightweight Product repository over HTTPS (zero SSH keys required):

```bash
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj.git
cd tyyoj
```

### Option A — Automated Bootstrap & Deploy

```bash
./scripts/install_prebuilt.sh --non-interactive
```

You may override ports via environment variables when bootstrapping (for example on an isolated port alongside another instance):

```bash
TYYOJ_HTTP_PORT=7729 TYYOJ_BRIDGE_PORT=9999 \
  ./scripts/install_prebuilt.sh --non-interactive
```

### Option B — Manual `.env.production` Setup & Deploy

1. Copy `.env.production.example` to `.env.production` (`chmod 600 .env.production`):
   ```bash
   cp .env.production.example .env.production
   chmod 600 .env.production
   ```
2. Set strong secrets (`openssl rand -hex 32`) for `TYYOJ_PG_PASSWORD`, `TYYOJ_REDIS_PASSWORD`, `TYYOJ_JWT_SECRET`, `TYYOJ_BRIDGE_SECRET`, `TYYOJ_CAMO_KEY`, `TYYOJ_INTERNAL_BROADCAST_SECRET`, `IDE_RUNNER_SECRET`, and `TYYOJ_CLOUDFLARED_ENCRYPTION_KEY`, plus `TYYOJ_PUBLIC_DOMAIN`, branding/SEO keys, `TYYOJ_DEFAULT_MATH_ENGINE` / `TYYOJ_MEDIA_MATH_ENGINE`, and `TYYOJ_OWNER_*`. See [`.env.production` Reference](site/env-branding-seo.md).
3. Deploy:
   ```bash
   ./scripts/deploy_prebuilt.sh
   ```

What `./scripts/deploy_prebuilt.sh` executes:
1. Acquires the `O_CLOEXEC` maintenance lock (`scripts/maintenance_lock.sh`) so child Podman processes never hold stale lock FDs.
2. Validates `.env.production` (`TYYOJ_ENV=production` and non-placeholder secrets).
3. Clones/reads lightweight Node/Docs repos over HTTPS into `./sources/` (`tyyoj-frontend`, `tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`).
4. Runs `npm ci --include=dev && npm run build` locally inside `./sources/tyyoj-frontend` (reuse cached `node_modules` with `--fast`).
5. Pulls prebuilt Rust OCI images (`tyyoj-backend`, `tyyoj-judge`, `tyyoj-ide-runner`) from `ghcr.io/toiyeuyuriiiiionlinejudge/*` (never runs `cargo`), tags `localhost/tyyoj-judge:latest` + `localhost/tyyoj-ide-runner:latest` for on-demand 1-to-1 provisioning, and builds local Node/Static/Backup images (`tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`, `tyyoj-backup`).
6. Starts PostgreSQL 17 & Redis 7.4, synchronizes the `tyyoj` PostgreSQL role password idempotently via local socket (`ALTER ROLE`), and verifies real TCP `scram-sha-256` auth before running migrations.
7. Runs embedded SQLx migrations (`001_initial_schema.sql` .. `004_managed_judges_and_ide_runners.sql`) and one-time initial owner + baseline language seeding (skip with `--skip-migrate` on fast code/UI redeploys).
8. Starts the 8 core containers with **0 default Judges & 0 default IDE Runners**, waits until `/api/v2/health` reports `"status": "ok"`, `"environment": "production"`, `"database": "up"`, `"redis": "up"`, and automatically reconciles any configured managed Judges / IDE Runners cleanly across upgrades.

> **[!TIP]** **First-Time Judge & IDE Runner Provisioning:** Log in as `owner`, open **Admin -> Judges & IDE Runners**, and create dedicated 1-to-1 Podman containers for Judges and Live Code IDE Runners with custom `CPU`, `RAM`, `PIDs`, and `Concurrency` limits. `./update.sh` preserves all managed workers automatically across upgrades.

---

<a id="4-verify-health-docs--containers"></a>

## 4. Verify Health, Docs & Containers

```bash
HTTP_PORT="${TYYOJ_HTTP_PORT:-7729}"
podman ps --filter "name=tyyoj-" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
curl -fsS "http://127.0.0.1:${HTTP_PORT}/api/health" | jq .
curl -fsS "http://127.0.0.1:${HTTP_PORT}/api/v2/health" | jq -e '
  .status == "ok"
  and .environment == "production"
  and .database == "up"
  and .redis == "up"
'
curl -fsI "http://127.0.0.1:${HTTP_PORT}/docs/" | head -n 5
```

For fast subsequent UI/config updates:

```bash
./scripts/deploy_prebuilt.sh --fast --skip-migrate
```

---

<a id="5-upgrading-prebuilt-releases"></a>

## 5. Upgrading Prebuilt Releases

Prebuilt installations (`tyyoj` and `tyyoj-installer`) ALWAYS track synchronized `:latest` Rust images published directly by their owning repositories (`tyyoj-backend:latest`, `tyyoj-judge:latest`, `tyyoj-ide-runner:latest`). To upgrade:

```bash
cd ~/tyyoj
git pull
./update.sh
```

What `./update.sh` (or `./scripts/update_prebuilt.sh`) does automatically:
1. Acquires the `O_CLOEXEC` maintenance lock cleanly.
2. Creates a timestamped `chmod 600` backup (`.env.production.bak.*`) when needed and **non-destructively appends** any new keys from `.env.production.example` into `.env.production` without modifying existing secrets or settings.
3. Refreshes lightweight HTTPS frontend/Node/docs repos under `./sources/` (skip with `--no-subrepo-pull`).
4. Runs an immediate pre-migration backup via `tyyoj-backup-prod` before applying migrations (skip with `--skip-backup`).
5. Runs `./scripts/deploy_prebuilt.sh` to pull `:latest` GHCR Rust images, rebuild frontend/`npm` layers, migrate PostgreSQL, restart containers cleanly, and verify `/api/v2/health`.
6. Prunes dangling Podman images after `/api/v2/health` passes green (`podman image prune -f`, skip with `--no-prune`).

Supported flags: `--pull-self`, `--no-subrepo-pull`, `--no-pull`, `--skip-backup`, `--skip-migrate`, `--fast`, `--no-prune`, `--compact`.

Standalone Linux `x86_64` prebuilt binaries and `SHA256SUMS` are published per component at:
- [`tyyoj-backend/releases/latest`](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-backend/releases/latest)
- [`tyyoj-judge/releases/latest`](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-judge/releases/latest)

---

<a id="6-backups-restore--clean-reset"></a>

## 6. Automated Backups, Restore Verification & Clean Reset

`tyyoj-backup-prod` runs strictly read-only (`cap_drop: ALL`, `DAC_READ_SEARCH`, zero `podman.sock`), schedules daily backups at **`03:00` (`Asia/Ho_Chi_Minh`, UTC+7)**, and retains `${TYYOJ_BACKUP_RETENTION_DAYS:-7}` days under `${TYYOJ_BACKUP_HOST_DIR:-$HOME/backups/tyyoj}`.

```bash
# Run an immediate verified backup
./scripts/backup_prebuilt.sh

# Dry-run verify a timestamped backup directory in an isolated scratch DB + volumes
./scripts/restore_prebuilt.sh --verify-only ~/backups/tyyoj/<YYYYMMDD_HHMMSS>

# Full restore from backup
./scripts/restore_prebuilt.sh ~/backups/tyyoj/<YYYYMMDD_HHMMSS>

# Clean destructive wipe (containers, 6 named volumes, networks, caches)
./scripts/reset_prebuilt_clean.sh --yes-wipe-prod
```

---

*Vietnamese version: [Hướng dẫn Triển khai Product](vi/PRODUCTION_SETUP.md) • Build-from-source guide: [`tyyoj-docs-src`](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src)*
