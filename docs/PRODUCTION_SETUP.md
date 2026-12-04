# Production Setup — Toi Yêu Yuri Online Judge (TYYOJ)

> This guide covers deploying TYYOJ on a production Linux server using **rootless Podman** on Port `7729`.
> For local development and isolated CI testing, see [Podman Orchestration & Test Isolation](site/deployment.md).

---

## Table of Contents

1. [Server Sizing & Kernel Preparation](#1-server-sizing--kernel-preparation)
2. [Podman Installation, Rootless Socket & Firewall](#2-podman-installation-rootless-socket--firewall)
3. [Repository Checkout, Secrets & Bootstrap](#3-repository-checkout-secrets--bootstrap)
4. [Public Ingress: Cloudflare Tunnel (A) or Direct Reverse Proxy (B)](#4-public-ingress)
5. [Scaling Remote Judge Workers](#5-scaling-remote-judge-workers)
6. [Systemd Quadlets, Backups, Upgrades & Troubleshooting](#6-systemd-quadlets-backups-upgrades--troubleshooting)

---

## 1. Server Sizing & Kernel Preparation

### Hardware Tiers

| Tier | vCPU | RAM | NVMe | Recommended for |
|------|------|-----|------|-----------------|
| Minimal | 2 | 4 GB | 40 GB | Personal / small contest |
| Standard | 4 | 8 GB | 80 GB | Up to ~500 concurrent users |
| Large | 8 | 16 GB | 200 GB | Multi-contest, high traffic |
| Judge-only | 4 | 8 GB | 40 GB | Dedicated remote judge node |

> **[!NOTE]** The `tyyoj-judge` container requires `SYS_PTRACE` + `SYS_ADMIN` for the `cptbox` sandbox.
> Run `tyyoj-judge` on a **dedicated node or isolated VM** when maximal host isolation is required.

### Kernel & cgroup v2 Requirements

```bash
# Minimum kernel: 5.15 LTS (cgroup v2 required)
uname -r

# Confirm cgroup v2 is active
mount | grep cgroup2
# Expected: cgroup2 on /sys/fs/cgroup type cgroup2 ...

# If not active, add to /etc/default/grub:
# GRUB_CMDLINE_LINUX="systemd.unified_cgroup_hierarchy=1"
# Then: sudo update-grub && sudo reboot
```

### Recommended sysctl Tuning

```bash
# /etc/sysctl.d/99-tyyoj.conf
sudo tee /etc/sysctl.d/99-tyyoj.conf >/dev/null <<'EOF'
# Network performance
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_fin_timeout = 15

# File descriptors
fs.file-max = 1048576
fs.inotify.max_user_watches = 524288

# Virtual memory
vm.overcommit_memory = 1
vm.swappiness = 10
EOF

sudo sysctl --system
```

---

## 2. Podman Installation, Rootless Socket & Firewall

### Install Podman, podman-compose & Utilities

```bash
# Fedora / RHEL 9+
sudo dnf install -y podman podman-compose zstd curl git jq

# Ubuntu 22.04+ / Debian 12+
sudo apt-get update && sudo apt-get install -y podman python3-podman-compose zstd curl git jq
```

### Configure Rootless Podman & User Socket

```bash
# Enable lingering for the deploy user (keeps rootless containers running after logout)
sudo loginctl enable-linger "$USER"

# Verify subuid/subgid mapping
grep "^$USER:" /etc/subuid   # Expected: $USER:100000:65536
grep "^$USER:" /etc/subgid

# If missing, allocate subuid/subgid ranges and migrate:
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 "$USER"
podman system migrate

# Enable and verify the rootless Podman API socket (default for non-root deploys)
systemctl --user enable --now podman.socket
systemctl --user status podman.socket --no-pager
ls -la "/run/user/$(id -u)/podman/podman.sock"

# Optional rootful Podman API socket (only if running Compose as root)
# sudo systemctl enable --now podman.socket
# ls -la /run/podman/podman.sock
```

> **[!NOTE]** **Rootless vs. Rootful `podman.socket` for Web UI Auto-Provisioning:**
> Both **Admin → Judges** (`tyyoj-judge-<name>`) and **Admin → Cloudflared** (`tyyoj-cloudflared`) talk to Podman via the mounted socket inside `tyyoj-backend` (`CONTAINER_HOST=unix:///run/podman/podman.sock`).
> - **Rootless (default):** Enable `systemctl --user enable --now podman.socket` and keep `TYYOJ_PODMAN_SOCK=/run/user/1000/podman/podman.sock` (or `/run/user/$(id -u)/podman/podman.sock`).
> - **Rootful:** Enable `sudo systemctl enable --now podman.socket` and set `TYYOJ_PODMAN_SOCK=/run/podman/podman.sock` in `.env` / `.env.production`.
> `podman-compose.yml` and `podman-compose.prod.yml` mount `${TYYOJ_PODMAN_SOCK}` at `/run/podman/podman.sock` with `security_opt: [label=disable]` and use the bundled `podman-remote` client inside `Containerfile.backend`.

### Registry Configuration

```bash
# Configure default search registry (all base images pull from docker.io; app assets have zero external CDNs)
mkdir -p ~/.config/containers
cat > ~/.config/containers/registries.conf <<'EOF'
unqualified-search-registries = ["docker.io"]

[[registry]]
location = "docker.io"
EOF
```

### Firewall Rules (`firewalld` / `ufw`)

```bash
# Option 1: firewalld (RHEL / Fedora)
sudo firewall-cmd --permanent --add-port=7729/tcp
# Allow TCP bridge port 9999 ONLY from trusted remote judge node IPs (replace JUDGE_IP)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="JUDGE_IP" port port="9999" protocol="tcp" accept'
sudo firewall-cmd --reload

# Option 2: ufw (Ubuntu / Debian)
sudo ufw allow 7729/tcp
sudo ufw allow from JUDGE_IP to any port 9999 proto tcp
sudo ufw reload
```

> **[!IMPORTANT]** Never expose PostgreSQL (`5432`) or Redis (`6379`) on the host firewall in production; `podman-compose.prod.yml` keeps both strictly on the internal `tyyoj-net-prod` bridge network.

---

## 3. Repository Checkout, Secrets & Bootstrap

### Clone All 9 Repositories

```bash
export TYYOJ_ROOT=/opt/tyyoj   # Or /path/to/tyyoj
mkdir -p "$TYYOJ_ROOT" && cd "$TYYOJ_ROOT"

for repo in tyyoj tyyoj-docs tyyoj-shared tyyoj-backend tyyoj-judge \
            tyyoj-realtime tyyoj-frontend tyyoj-media tyyoj-infra; do
  git clone "https://github.com/toiyeuyuriiiiionlinejudge/${repo}.git"
done
```

### Generate & Set Secrets (`.env.production`)

```bash
cd "$TYYOJ_ROOT/tyyoj-infra"

# Copy template to .env.production
cp .env.production.example .env.production

# Generate independent 64-char hex secrets (256-bit)
for var in TYYOJ_SESSION_SECRET TYYOJ_JWT_SECRET TYYOJ_BRIDGE_AUTH_KEY \
           TYYOJ_INTERNAL_BROADCAST_SECRET TYYOJ_CLOUDFLARED_ENCRYPTION_KEY CAMO_KEY; do
  secret=$(openssl rand -hex 32)
  sed -i "s|REPLACE_WITH_openssl_rand_-hex_32|${secret}|1" .env.production
done

# Set a strong PostgreSQL password
DB_PASS=$(openssl rand -hex 24)
sed -i "s|CHANGE_ME_STRONG_DB_PASSWORD|${DB_PASS}|g" .env.production

# Set your public domain (no trailing slash)
sed -i "s|https://your-domain.example.com|https://YOURDOMAIN.TLD|g" .env.production

# Set initial owner credentials (password MUST be >= 12 characters; 16+ recommended)
sed -i "s|INITIAL_OWNER_USERNAME=admin|INITIAL_OWNER_USERNAME=your_username|" .env.production
sed -i "s|INITIAL_OWNER_EMAIL=admin@your-domain.example.com|INITIAL_OWNER_EMAIL=your@email.com|" .env.production
sed -i "s|INITIAL_OWNER_PASSWORD=CHANGE_ME_TO_A_VERY_STRONG_PASSWORD_min16chars|INITIAL_OWNER_PASSWORD=YourStrongPass12+Chars!|" .env.production

chmod 600 .env.production
```

> **[!NOTE]** Database & Redis URLs in `.env.production`:
> `.env.production.example` sets `TYYOJ_DATABASE_URL=postgres://tyyoj:...@localhost:5432/tyyoj` and `TYYOJ_REDIS_URL=redis://127.0.0.1:6379/0` for host-side CLI tools. Inside `podman/podman-compose.prod.yml`, containerized services automatically connect using `@postgres:5432/tyyoj` and `redis://redis:6379/0` with `${TYYOJ_PG_PASSWORD}`. If you run `tyyoj-backend` directly inside a container referencing `.env.production` (or Quadlets), update `@localhost` to `@postgres` (or `@tyyoj-postgres`) and `127.0.0.1` to `redis` (or `tyyoj-redis`), and ensure `TYYOJ_ENV=production` is set.

> **[!IMPORTANT]** Strict One-Time `.env` Bootstrap Lock:
> `INITIAL_OWNER_USERNAME`, `INITIAL_OWNER_EMAIL`, and `INITIAL_OWNER_PASSWORD` (and legacy `ADMIN_*` aliases) are consumed **strictly once** inside an atomic database transaction guarded by `misc_config('initial_owner_bootstrapped') = 'true'` OR `EXISTS(SELECT 1 FROM users WHERE admin_tier = 'owner')`. Once bootstrapped, subsequent restarts or `--seed-only` runs never recreate deleted or renamed owner accounts and never reset changed passwords. You may safely clear `INITIAL_OWNER_*` from `.env.production` after the initial deploy.

> **[!CAUTION]** Never commit `.env.production` to Git. It is gitignored across all TYYOJ repositories.

### Build Images & Run First Deploy

```bash
cd "$TYYOJ_ROOT/tyyoj-infra/scripts"
chmod +x deploy_prod_port7729.sh backup_prod.sh restore_prod.sh

./deploy_prod_port7729.sh
```

`./deploy_prod_port7729.sh` executes the full production bootstrap:
1. Verifies `TYYOJ_ENV=production` and validates required secrets (aborts on any `REPLACE_WITH` or `CHANGE_ME` placeholder; `INITIAL_OWNER_*` are required only while the database is unbootstrapped).
2. Builds frontend `dist/` and all production Podman images, creates `tyyoj-net` / `tyyoj-net-prod` and persistent volumes (`tyyoj_pg_data`, `tyyoj_redis_data`, `tyyoj_problems_data`, `tyyoj_media_data`, `tyyoj_avatars_data`, `tyyoj_cloudflared_data`).
3. Starts PostgreSQL (`17-alpine`) and Redis (`7.4-alpine`) and waits for healthy status.
4. Applies embedded SQLx schema migrations (`001_consolidated_schema.sql` and `002_admin_user_profile_management.sql`, embedded via `sqlx::migrate!("./migrations")`) with `--migrate-only`.
5. Runs `--seed-only`: seeds the initial `owner` account strictly once (`INITIAL_OWNER_*` + `misc_config('initial_owner_bootstrapped') = 'true'`), supported programming languages, and idempotent baseline navbar items — **zero demo users, demo problems, or demo contests**.
6. Boots the full `podman-compose.prod.yml` stack on Port `7729`.

### Verify the Stack

```bash
# Check all running containers
podman ps --filter "name=tyyoj-" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Verify health endpoint
curl -s http://localhost:7729/api/v2/health | jq .

# Tail backend logs
podman logs tyyoj-backend-prod --tail 50
```

---

## 4. Public Ingress

TYYOJ listens on `127.0.0.1:7729` (and `7729` inside the Podman network). Expose it over HTTPS using either **Path A (Cloudflare Tunnel)** or **Path B (Direct Reverse Proxy TLS)**.

### Path A — Cloudflare Tunnel (`cloudflared` Web UI)

Cloudflare Tunnel provides free TLS termination, DDoS protection, and hides your origin server IP without opening inbound ports `80`/`443`.

1. **Create a Tunnel** in the Cloudflare Zero Trust dashboard and copy your Tunnel Token (or credentials JSON + Tunnel ID).
2. **Log in to TYYOJ** as the initial `owner` user at `http://localhost:7729`.
3. **Open Admin → Cloudflared** (`/admin?tab=cloudflared`).
4. Paste your **Tunnel Token** (or JSON credentials), confirm the default origin rule points to `http://tyyoj-nginx:7729` (resolved over the Podman network `tyyoj-net-prod` / `tyyoj-net`), and click **Save & Start Tunnel**.

> **[!TIP]** **Encryption at Rest:** Tunnel tokens and credentials are encrypted in PostgreSQL using **HMAC-SHA256 CTR + Encrypt-then-MAC** keyed with `TYYOJ_CLOUDFLARED_ENCRYPTION_KEY` / `TYYOJ_SESSION_SECRET`. Secrets are never returned in plaintext by the API and are scrubbed (`[REDACTED]`) in `/logs`.

> **[!IMPORTANT]** **Containerized Backend & `podman.socket` Requirement:**
> Web UI auto-provisioning invokes `podman` (`podman-remote` inside `Containerfile.backend`) over `/run/podman/podman.sock` (`CONTAINER_HOST=unix:///run/podman/podman.sock`) to manage `tyyoj-cloudflared` and `tyyoj-judge-*` containers.
> - If `tyyoj-backend` runs natively on the **host**, `podman` is available directly.
> - If `tyyoj-backend` runs **inside Compose** (`podman-compose.yml` / `podman-compose.prod.yml`), verify `podman.socket` is active on the host (rootless `/run/user/$(id -u)/podman/podman.sock` or rootful `/run/podman/podman.sock` via `TYYOJ_PODMAN_SOCK`) and mounted into `tyyoj-backend` with `security_opt: [label=disable]`.
> - Otherwise, click **Export `config.yml`** in the Web UI (or read `/var/lib/tyyoj/cloudflared/config.yml`) and run `cloudflared` directly via a rootless Podman container or systemd Quadlet attached to `tyyoj-net-prod` targeting `http://tyyoj-nginx:7729`:
> ```bash
> podman run -d --name tyyoj-cloudflared \
>   --restart=unless-stopped --cap-drop=ALL --security-opt=no-new-privileges --read-only \
>   --network tyyoj-net-prod \
>   -v tyyoj_cloudflared_data:/etc/cloudflared:ro,Z \
>   -e TUNNEL_TOKEN="YOUR_CLOUDFLARE_TUNNEL_TOKEN" \
>   docker.io/cloudflare/cloudflared:latest tunnel --no-autoupdate run
> ```

### Path B — Direct Reverse Proxy TLS (Host Nginx & Caddy 2)

If you manage TLS certificates directly on the host (e.g., Let's Encrypt):

#### Option B1: Host Nginx + Certbot

```nginx
# /etc/nginx/conf.d/tyyoj.conf
server {
    listen 80;
    server_name your-domain.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.example.com;

    ssl_certificate     /etc/letsencrypt/live/your-domain.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # Match TYYOJ's 256 MB chunked/media upload ceiling + overhead
    client_max_body_size 260M;

    # Socket.IO WebSocket upgrade
    location /socket.io/ {
        proxy_pass         http://127.0.0.1:7729;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 86400s;
    }

    location / {
        proxy_pass         http://127.0.0.1:7729;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_read_timeout 86400s;
    }
}
```

```bash
sudo nginx -t && sudo certbot --nginx -d your-domain.example.com && sudo systemctl reload nginx
```

#### Option B2: Caddy 2 (Automatic HTTPS)

```caddyfile
# /etc/caddy/Caddyfile
your-domain.example.com {
    request_body {
        max_size 260MB
    }

    reverse_proxy 127.0.0.1:7729 {
        header_up Host {host}
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
}
```

```bash
sudo caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
```

---

## 5. Scaling Remote Judge Workers

Each remote `tyyoj-judge` worker connects back to `tyyoj-backend` over TCP bridge port `9999`. Because `tyyoj-infra/podman/Containerfile.judge` compiles both `tyyoj-shared` and `tyyoj-judge`, you must clone **all 3 required repositories** into a shared workspace directory.

### Local Auto-Start & Remote Judge Nodes

1. **Create a Judge Server in Web UI**: Open **Admin → Judges** (`/admin?tab=judges`) and click **Create Judge Server**. Leave **Auto-start local Podman container** checked to launch `tyyoj-judge-<name>` automatically over the mounted `podman.socket` using qualified image `localhost/tyyoj-judge:latest` (plus dynamic network and `problems_data` volume detection).
2. **Manual Start / Diagnostics**: If the socket or image is unavailable locally, DB creation still succeeds and the modal displays **Manual Start Required**, the exact diagnostic error, a **Retry Auto-Start** button (`POST /api/v2/admin/judges/:id/provision-container`), and a copy-paste-safe `--network=host` `podman run` command.
3. **Restrict Port `9999`**: Ensure your main server firewall allows port `9999/tcp` **only** from remote judge node IP(s).
4. **Clone, Sync Testdata, Build & Run** on the local or remote judge machine:

```bash
# 1. Clone all 3 required repositories into a shared workspace directory
mkdir -p ~/tyyoj-judge-node && cd ~/tyyoj-judge-node
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-shared.git
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-judge.git
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-infra.git

# 2. Build from the parent workspace directory with qualified tag `localhost/tyyoj-judge:latest`
podman build -f tyyoj-infra/podman/Containerfile.judge -t localhost/tyyoj-judge:latest .

# 3. Sync /var/problems (e.g. via rsync/NFS/read-only volume), then run:
# For same-host manual launch use `--network=host` + `TYYOJ_BRIDGE_HOST=127.0.0.1`;
# for remote nodes pass `--restart=unless-stopped` + `-e TYYOJ_BRIDGE_HOST=MAIN_SERVER_IP`.
podman run -d \
  --name tyyoj-judge-worker-2 \
  --restart=unless-stopped \
  --pull=never \
  --network=host \
  --cap-drop=ALL \
  --cap-add=SYS_PTRACE \
  --cap-add=SYS_ADMIN \
  --security-opt seccomp=unconfined \
  -e TYYOJ_ENV=production \
  -e TYYOJ_BRIDGE_HOST=127.0.0.1 \
  -e TYYOJ_BRIDGE_PORT=9999 \
  -e TYYOJ_JUDGE_NAME=worker-2 \
  -e TYYOJ_BRIDGE_AUTH_KEY=YOUR_BRIDGE_AUTH_KEY \
  -e TYYOJ_PROBLEMS_DIR=/var/problems \
  -v tyyoj_problems_data:/var/problems:ro \
  localhost/tyyoj-judge:latest
```

> **[!IMPORTANT]** Always pass `TYYOJ_ENV=production`, mount problem testdata read-only (`:ro,Z`), and restrict TCP bridge port `9999` strictly to trusted judge node IPs.

---

## 6. Systemd Quadlets, Backups, Upgrades & Troubleshooting

### Systemd Quadlets (Auto-Start on Boot)

Production Quadlet unit files live in `tyyoj-infra/podman/systemd/`:
- `install_systemd_quadlet.sh`
- `tyyoj.network` & `tyyoj-{pgdata,redisdata,problems,media,avatars,cloudflared}.volume`
- `tyyoj-postgres.container`, `tyyoj-redis.container`, `tyyoj-backend.container`, `tyyoj-judge.container`, `tyyoj-realtime.container`, `tyyoj-media.container`, `tyyoj-docs.container`, `tyyoj-nginx.container.in`

```bash
# Install Quadlet units into ~/.config/containers/systemd/ (renders @TYYOJ_ROOT@ dynamically) and reload systemd user manager
cd "$TYYOJ_ROOT/tyyoj-infra/podman/systemd"
./install_systemd_quadlet.sh

# Start core services (WantedBy=default.target enables auto-start on boot with linger active)
systemctl --user start \
  tyyoj-postgres.service \
  tyyoj-redis.service \
  tyyoj-backend.service \
  tyyoj-judge.service \
  tyyoj-realtime.service \
  tyyoj-media.service \
  tyyoj-docs.service \
  tyyoj-nginx.service

# Check status
systemctl --user status tyyoj-nginx.service tyyoj-backend.service --no-pager
```

### Automated Backups (`backup_prod.sh`)

```bash
# Run an immediate backup
"$TYYOJ_ROOT/tyyoj-infra/scripts/backup_prod.sh"

# Schedule daily backups at 03:00 (cron)
crontab -e
# Add:
# 0 3 * * * /path/to/tyyoj/tyyoj-infra/scripts/backup_prod.sh >> ~/logs/tyyoj-backup.log 2>&1
```

Backups are stored in `~/backups/tyyoj/<YYYYMMDD_HHMMSS>/` (override via `TYYOJ_BACKUP_DIR`) and include:
- `tyyoj_db_*.dump` — PostgreSQL custom-format dump (`pg_dump -Fc`, compatible with `pg_restore`)
- `tyyoj_*.tar.zst` — `zstd`-compressed archives of all persistent Podman volumes (`pg_data`, `redis_data`, `problems_data`, `media_data`, `avatars_data`, `cloudflared_data`)
- `SHA256SUMS` — Integrity checksums for every archive
- Automatic 7-day retention pruning (configurable via `TYYOJ_BACKUP_RETENTION_DAYS`)

### Restore from Backup (`restore_prod.sh`)

```bash
# Verify SHA256SUMS, stop app containers, restore PostgreSQL + volumes, and restart stack
# WARNING: DESTRUCTIVE — replaces all current production database and volume data
"$TYYOJ_ROOT/tyyoj-infra/scripts/restore_prod.sh" ~/backups/tyyoj/20260101_030000
```

### Rebaseline Legacy Databases

Existing databases originally initialized with the legacy `001`..`018` incremental SQL files must be rebaselined **once** before starting a release built on `001_consolidated_schema.sql`:

1. Create a fresh safety backup first (`./backup_prod.sh`).
2. Run the rebaseline script to align `_sqlx_migrations` and clean up removed legacy artifacts (`profiles.language_id`, `comments.contest_id`, view `contest_participations`, redundant indexes `idx_organization_members_org_user` & `idx_contest_registrations_contest`, redundant inline `contests_key_key` constraint, and `problems.difficulty` replaced by `problems.difficulty_rating`):

```bash
cd "$TYYOJ_ROOT/tyyoj-infra/scripts"
./rebaseline_sqlx_migrations.sh --yes
```

3. Proceed with the normal rolling upgrade (`./deploy_prod_port7729.sh`). Fresh databases do **not** need this step; they apply `001_consolidated_schema.sql` automatically.

### Rolling Upgrade (All 9 Repositories)

```bash
cd "$TYYOJ_ROOT"

# 1. Pull updates across all 9 repositories (including tyyoj-docs)
for repo in tyyoj tyyoj-docs tyyoj-shared tyyoj-backend tyyoj-judge \
            tyyoj-realtime tyyoj-frontend tyyoj-media tyyoj-infra; do
  git -C "$repo" pull --ff-only
done

# 2. Rebuild dist/ + images, apply consolidated SQLx migration, and rolling-restart stack
cd tyyoj-infra/scripts
./deploy_prod_port7729.sh

# 3. Verify health
curl -s http://localhost:7729/api/v2/health | jq .
```

### Common Troubleshooting

| Symptom | Command | Likely Cause |
|---------|---------|--------------|
| Backend container exits | `podman logs tyyoj-backend-prod --tail 100` | Missing `.env.production` secret, wrong DB URL (`@postgres` vs `@localhost`), or migration error |
| Nginx `502 Bad Gateway` | `podman ps --filter name=tyyoj-` | `tyyoj-backend-prod`, `tyyoj-realtime-prod`, or `tyyoj-docs-prod` not healthy |
| Postgres fails to start | `podman logs tyyoj-postgres-prod --tail 100` | Volume SELinux `:Z` label/permission mismatch or corrupt data dir |
| Redis OOM | `podman stats tyyoj-redis-prod` | Increase memory limit in `podman-compose.prod.yml` |
| Judge cannot connect | `podman logs tyyoj-judge-prod --tail 100` | Mismatched `TYYOJ_BRIDGE_AUTH_KEY`, missing `--network=host` for `127.0.0.1` bridge, or firewall blocking TCP `9999` |
| Judge Auto-Start fails | `podman image exists localhost/tyyoj-judge:latest` | `podman.socket` not mounted/enabled (`TYYOJ_PODMAN_SOCK`) or `localhost/tyyoj-judge:latest` image not built yet (click **Retry Auto-Start** after building/enabling socket) |
| Cloudflared UI cannot start | `podman logs tyyoj-backend-prod \| grep -i cloudflared` | `podman-remote` / `podman.sock` unavailable inside backend container (see Section 2 & Section 4 Path A) |

```bash
# Stream logs for all TYYOJ production containers
mkdir -p ~/logs
podman logs --follow $(podman ps --filter "name=tyyoj-" -q) 2>&1 | tee ~/logs/tyyoj-combined.log
```

---

*This document is part of the [Toi Yêu Yuri Online Judge](https://github.com/toiyeuyuriiiiionlinejudge) project documentation.*
*Vietnamese version: [Hướng dẫn Triển khai Production](vi/PRODUCTION_SETUP.md)*
