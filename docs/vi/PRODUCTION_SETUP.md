# Triển Khai Production (Bản Product Dựng Sẵn) — Toi Yêu Yuri Online Judge (`TYYOJ`)

> **[!NOTE]** **Mô hình phân phối:** Tài liệu này hướng dẫn cài **TYYOJ** từ kho Product gọn nhẹ ([**`toiyeuyuriiiiionlinejudge/tyyoj`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj)): **image Rust dựng sẵn từ GHCR + build `npm` cục bộ**.
> **Máy chủ đích KHÔNG cần cài Rust, `cargo` hay `rustc`.**
> Nếu muốn tự biên dịch toàn bộ Rust từ mã nguồn, hãy xem [**`tyyoj-docs-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src) và [**`tyyoj-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-src).

### Cách Nhanh Nhất — Trình Cài Đặt 1 Dòng (`curl`)

```bash
curl -fsSL https://raw.githubusercontent.com/toiyeuyuriiiiionlinejudge/tyyoj-installer/main/install.sh | bash
```

Hỗ trợ nhập tương tác qua `/dev/tty` + mở `.env.production` bằng `nano`, hoặc chạy tự động bằng cờ (`--domain oj.example.com --port 7729 --no-edit`). Bản dựng sẵn luôn tự động bám theo image `:latest` đồng bộ từ từng kho thành phần. Xem chi tiết toàn bộ biến tại [Tham chiếu `.env.production`, Thương hiệu & SEO](site/env-branding-seo.md).

---

## Mục Lục

1. [Yêu Cầu Hệ Thống & Nhân Linux](#1-yeu-cau-he-thong)
2. [Cài Podman Rootless, Node.js & Podman Compose](#2-podman-nodejs-compose)
3. [Clone Kho `tyyoj`, Cấu Hình `.env.production` & Triển Khai](#3-clone-cau-hinh-trien-khai)
4. [Kiểm Tra Health, Tài Liệu `/docs/` & Máy Chấm](#4-kiem-tra-he-thong)
5. [Nâng Cấp Phiên Bản Rust GHCR Mới](#5-nang-cap)
6. [Sao Lưu Tự Động, Kiểm Chứng Phục Hồi & Xóa Sạch](#6-sao-luu-phuc-hoi)

---

<a id="1-yeu-cau-he-thong"></a>

## 1. Yêu Cầu Hệ Thống & Nhân Linux

- **Hệ điều hành:** Linux `x86_64` nhân `>= 5.15`, bật **cgroup v2** (`mount | grep cgroup2`)
- **Công cụ bắt buộc:** `podman` (`>= 4.9`), `podman-compose` (`>= 1.3`, khuyến nghị `1.6.0`), **Node.js `>= 20 LTS`** (khuyến nghị `v24.24.0 LTS`) + `npm`, `git`, `python3`, `curl`, `openssl`, `jq`, `zstd`, `util-linux` (`flock`)
- **KHÔNG cần:** Rust, `rustup`, `cargo`, hay `rustc`

| Cấu hình | vCPU | RAM | Đĩa | Phù hợp cho |
|----------|------|-----|-----|-------------|
| Tối thiểu | 2 | 4 GB | 30 GB | Cá nhân / kỳ thi nhỏ |
| Tiêu chuẩn | 4 | 8 GB | 60 GB | Production (~500 thí sinh đồng thời) |
| Lớn | 8 | 16 GB | 150 GB | Nhiều kỳ thi, tải cao |

> **[!IMPORTANT]** Không bao giờ mở cổng PostgreSQL (`5432`) hoặc Redis (`6379`) ra firewall ngoài; `podman-compose.prebuilt.yml` giữ cả hai cô lập hoàn toàn trong mạng `tyyoj-net-prod`.

---

<a id="2-podman-nodejs-compose"></a>

## 2. Cài Podman Rootless, Node.js & Podman Compose

Cài gói nền tảng (Debian/Ubuntu):

```bash
sudo apt-get update && sudo apt-get install -y \
  podman podman-compose postgresql-client zstd curl git jq openssl python3 xz-utils ca-certificates util-linux
```

Bật `linger`, kiểm tra `subuid`/`subgid` và khởi chạy socket Podman rootless:

```bash
sudo loginctl enable-linger "$USER"
grep "^$USER:" /etc/subuid
grep "^$USER:" /etc/subgid
systemctl --user enable --now podman.socket
ls -la "/run/user/$(id -u)/podman/podman.sock"
```

Nếu hệ thống chưa có Node.js `>= 20`, tải Node.js v24.24.0 LTS kèm kiểm tra SHA-256:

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

Trên Debian 13 (mặc định có `podman-compose 1.3.0`), khuyến nghị cài `podman-compose 1.6.0` trong môi trường ảo người dùng:

```bash
python3 -m venv "$HOME/.local/opt/compose"
"$HOME/.local/opt/compose/bin/pip" install podman-compose==1.6.0
export PATH="$HOME/.local/opt/compose/bin:$PATH"
podman-compose --version
```

---

<a id="3-clone-cau-hinh-trien-khai"></a>

## 3. Clone Kho `tyyoj`, Cấu Hình `.env.production` & Triển Khai (Chỉ HTTPS)

Clone kho Product bằng HTTPS (không cần SSH key):

```bash
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj.git
cd tyyoj
```

### Cách A — Cài đặt & Triển khai tự động

```bash
./scripts/install_prebuilt.sh --non-interactive
```

Có thể đổi cổng HTTP/Bridge ngay từ biến môi trường:

```bash
TYYOJ_HTTP_PORT=7729 TYYOJ_BRIDGE_PORT=9999 \
  ./scripts/install_prebuilt.sh --non-interactive
```

### Cách B — Tự cấu hình `.env.production` & Deploy

1. Tạo `.env.production` quyền `0600` từ mẫu `.env.production.example`:
   ```bash
   cp .env.production.example .env.production
   chmod 600 .env.production
   ```
2. Điền chuỗi bí mật (`openssl rand -hex 32`), mật khẩu DB/Redis, tên miền công khai `TYYOJ_PUBLIC_DOMAIN`, cấu hình thương hiệu/SEO, `TYYOJ_DEFAULT_MATH_ENGINE` / `TYYOJ_MEDIA_MATH_ENGINE` và `TYYOJ_OWNER_*`. Xem đầy đủ tại [Tham chiếu `.env.production`, Thương hiệu & SEO](site/env-branding-seo.md).
3. Triển khai:
   ```bash
   ./scripts/deploy_prebuilt.sh
   ```

Quy trình `./scripts/deploy_prebuilt.sh` thực hiện:
1. Khóa bảo trì `O_CLOEXEC` (`scripts/maintenance_lock.sh`) để tiến trình con Podman không rò rỉ file descriptor gây lỗi `75`.
2. Kiểm tra `.env.production` và các bí mật bắt buộc.
3. Tải qua HTTPS các kho Node/Static nhẹ vào `./sources/` (`tyyoj-frontend`, `tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`).
4. Chạy `npm ci --include=dev && npm run build` cục bộ trong `./sources/tyyoj-frontend` (dùng `--fast` để tái sử dụng `node_modules` khi `package-lock.json` không đổi).
5. Kéo image Rust dựng sẵn từ `ghcr.io/toiyeuyuriiiiionlinejudge/*` (`tyyoj-backend`, `tyyoj-judge`, `tyyoj-ide-runner`) — **không chạy `cargo`** — gắn thẻ `localhost/tyyoj-judge:latest` và `localhost/tyyoj-ide-runner:latest`, đồng thời dựng local các container Node/Static/Backup.
6. Khởi động PostgreSQL 17 & Redis 7.4, đồng bộ mật khẩu `tyyoj` qua socket cục bộ (`ALTER ROLE`) và kiểm tra xác thực TCP `scram-sha-256` trước khi migrate.
7. Chạy migration SQLx (`001_initial_schema.sql` .. `004_managed_judges_and_ide_runners.sql`) và seed tài khoản `owner` ban đầu một lần duy nhất (dùng `--skip-migrate` khi chỉ cập nhật UI/Node nhanh).
8. Khởi chạy 8 container lõi với **0 máy chấm & 0 IDE Runner mặc định**, kiểm tra `/api/v2/health` đạt `"status": "ok"`, `"database": "up"`, `"redis": "up"`, và tự động đồng bộ lại các máy chấm / IDE Runner đã cấu hình khi nâng cấp.

> **[!TIP]** **Khởi tạo Máy chấm & IDE Runner lần đầu:** Đăng nhập `owner`, vào **Quản trị → Máy chấm & Ngôn ngữ** để tạo từng container Podman 1-1 riêng cho Máy chấm và Live Code IDE Runner kèm giới hạn `CPU`, `RAM`, `PIDs` và `Concurrency`. Lệnh `./update.sh` bảo toàn và nâng cấp các container này mà không làm mất worker.

---

<a id="4-kiem-tra-he-thong"></a>

## 4. Kiểm Tra Health, Tài Liệu `/docs/` & Máy Chấm

```bash
HTTP_PORT="${TYYOJ_HTTP_PORT:-7729}"
podman ps --filter "name=tyyoj-" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
curl -fsS "http://127.0.0.1:${HTTP_PORT}/api/v2/health" | jq -e '
  .status == "ok"
  and .environment == "production"
  and .database == "up"
  and .redis == "up"
'
curl -fsI "http://127.0.0.1:${HTTP_PORT}/docs/" | head -n 5
```

Cập nhật nhanh UI/Node:

```bash
./scripts/deploy_prebuilt.sh --fast --skip-migrate
```

---

<a id="5-nang-cap"></a>

## 5. Nâng Cấp Phiên Bản Rust GHCR Mới

Bản dựng sẵn (`tyyoj` và `tyyoj-installer`) luôn kéo đồng bộ cặp image `:latest` được phát hành trực tiếp từ kho sở hữu (`tyyoj-backend:latest`, `tyyoj-judge:latest`, `tyyoj-ide-runner:latest`). Sau khi kéo cập nhật kho Product bằng `git pull`, chạy lệnh hợp nhất ở thư mục gốc `~/tyyoj`:

```bash
cd ~/tyyoj
git pull
./update.sh
```

Quy trình `./update.sh` (tương đương `./scripts/update_prebuilt.sh`) thực hiện tự động:
1. Giữ khóa bảo trì `O_CLOEXEC`.
2. Tạo bản sao lưu `.env.production.bak.*` (`chmod 600`) khi có biến mới và **chỉ chèn bổ sung** các khóa mới từ `.env.production.example`, tuyệt đối không ghi đè khóa bí mật hay thiết lập sẵn có.
3. Làm mới các kho mã nguồn nhẹ (`tyyoj-frontend`, `tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`) trong `./sources/` (bỏ qua bằng `--no-subrepo-pull`).
4. Chạy sao lưu an toàn trước khi migrate qua `tyyoj-backup-prod` (bỏ qua bằng `--skip-backup`).
5. Gọi `./scripts/deploy_prebuilt.sh` để kéo các image Rust GHCR `:latest`, build lại UI/`npm`, chạy migration PostgreSQL, khởi động lại stack và kiểm tra `/api/v2/health`.
6. Sau khi `/api/v2/health` đạt chuẩn, tự động dọn dẹp image dư (`podman image prune -f`, bỏ qua bằng `--no-prune`).

Các cờ hỗ trợ: `--pull-self`, `--no-subrepo-pull`, `--no-pull`, `--skip-backup`, `--skip-migrate`, `--fast`, `--no-prune`, `--compact`.

Bản binary dựng sẵn độc lập (`linux x86_64`) kèm `SHA256SUMS` được từng kho phát hành tại:
- [`tyyoj-backend/releases/latest`](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-backend/releases/latest)
- [`tyyoj-judge/releases/latest`](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-judge/releases/latest)

---

<a id="6-sao-luu-phuc-hoi"></a>

## 6. Sao Lưu Tự Động, Kiểm Chứng Phục Hồi & Xóa Sạch

Container `tyyoj-backup-prod` chạy tối thiểu quyền (`cap_drop: ALL`, `DAC_READ_SEARCH`, không gắn `podman.sock`), tự động sao lưu hằng ngày lúc **`03:00` (`Asia/Ho_Chi_Minh`, UTC+7)** và giữ `7` ngày gần nhất tại `${TYYOJ_BACKUP_HOST_DIR:-$HOME/backups/tyyoj}`.

```bash
# Chạy sao lưu kiểm chứng ngay lập tức
./scripts/backup_prebuilt.sh

# Kiểm tra tính toàn vẹn bản sao lưu trong PostgreSQL & volume cô lập tạm thời
./scripts/restore_prebuilt.sh --verify-only ~/backups/tyyoj/<YYYYMMDD_HHMMSS>

# Phục hồi toàn phần từ bản sao lưu
./scripts/restore_prebuilt.sh ~/backups/tyyoj/<YYYYMMDD_HHMMSS>

# Xóa sạch hoàn toàn môi trường (container, 6 volume, mạng, bộ nhớ đệm)
./scripts/reset_prebuilt_clean.sh --yes-wipe-prod
```

---

*English version: [Prebuilt Production Setup](PRODUCTION_SETUP.md) • Tài liệu biên dịch từ mã nguồn: [`tyyoj-docs-src`](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src)*
