# Podman & Host Hardening Guide

`TYYOJ` strictly mandates rootless **Podman** container orchestration (`podman-compose` / systemd Quadlets) across ingress, platform services, ephemeral Live IDE sandboxes, and `tyyoj-cloudflared`.

## 1. Ephemeral Sandbox & Cloudflared Hardening
When executing code inside `POST /api/v2/ide/run`, `tyyoj-backend/src/ide_runner.rs` spawns isolated containers using:
- `--network=none`: Zero outbound or loopback network access from untrusted code.
- `--read-only`: Immutable container root filesystem; scratch writes restricted to `/work:rw`.
- `--cap-drop=ALL` & `--security-opt=no-new-privileges`: Drops all Linux capabilities and prevents `setuid`/`setgid` escalation.
- `--pids-limit=32`, `--memory == --memory-swap`, `--cpus=1.0`, `--user 65534:65534`.

Similarly, `tyyoj-backend` provisions `tyyoj-cloudflared` with `--cap-drop=ALL`, `--security-opt=no-new-privileges`, `--read-only`, `--restart=unless-stopped`, and read-only `:ro` config volume mapping pointing only at `http://tyyoj-nginx:7729`.

## 2. Host & Socket Permissions
- **Rootless Podman Engine**: Prefer non-root systemd Quadlet services over privileged sockets.
- **Problem, Media, Avatar & Tunnel Directories**: Store persistent assets under `/var/lib/tyyoj/problems` (`TYYOJ_PROBLEMS_DIR`), `/var/lib/tyyoj/media` (`TYYOJ_MEDIA_DIR`), `/var/lib/tyyoj/media/avatars` (`TYYOJ_AVATARS_DIR`), and `/var/lib/tyyoj/cloudflared` (`TYYOJ_CLOUDFLARED_DIR`), owned strictly by the dedicated `tyyoj` user (`0750` for problems/media/avatars; `0700` directory and `0600` files for `/var/lib/tyyoj/cloudflared`).
- **Temp Staging Cleanup**: `/tmp/tyyoj_uploads` stores staged chunks prior to SHA-256 verification and is swept every 300 seconds.

## 3. Production Secrets & Environment Separation
Always override development defaults and keep `TYYOJ_ENV=production` cleanly isolated from `test` environments:
- `TYYOJ_DATABASE_URL`: Strong credentials over loopback or internal `tyyoj-net` / `tyyoj-net-prod`. Automated test suites must target `tyyoj_test`, never `tyyoj`.
- `TYYOJ_REDIS_URL`: Dedicated loopback/internal Redis (`7.4`), keeping production on DB `0` and isolated tests on DB `1`.
- `TYYOJ_SESSION_SECRET`, `TYYOJ_JWT_SECRET`, `TYYOJ_BRIDGE_AUTH_KEY`, `CAMO_KEY`, `TYYOJ_INTERNAL_BROADCAST_SECRET`, `TYYOJ_CLOUDFLARED_ENCRYPTION_KEY`: Generate high-entropy 64+ character hex secrets per deployment (`openssl rand -hex 32`).
