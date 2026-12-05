# Điều Phối Podman (:7729), Phát Triển & Cô Lập Kiểm Thử

TYYOJ sử dụng kiến trúc container **Podman rootless** cho cả môi trường vận hành chính thức, Live IDE cô lập, container `tyyoj-cloudflared` và bộ kiểm thử tự động — tuyệt đối không phụ thuộc Docker.

> Để xem hướng dẫn chi tiết triển khai máy chủ thực tế (sizing, secrets, reverse proxy TLS, máy chấm từ xa và sao lưu), xem [Hướng dẫn Triển khai Production](../PRODUCTION_SETUP.md).

---

## 1. Cổng Ingress Mặc Định `7729`

Mọi lưu lượng HTTP/WebSocket hợp nhất sau cổng Nginx **`7729`**:

| Môi trường | URL Ingress | Compose / Script | Cơ sở dữ liệu | Redis DB |
|---|---|---|---|---|
| Sản xuất (Podman) | `http://localhost:7729/` | `podman/podman-compose.prod.yml` / `scripts/deploy_prod_port7729.sh` | `tyyoj` | `0` |
| Phát triển cục bộ | `http://localhost:7729/` | `scripts/deploy_port7729.sh` | `tyyoj` | `0` |
| Kiểm thử cô lập CI | `http://127.0.0.1:17729/` | `podman/podman-compose.test.yml` / `scripts/run_isolated_tests.sh` | `tyyoj_test` | `1` |

> **Chuyển đổi từ Port `80`:** Kịch bản cũ `scripts/deploy_dev_port80.sh` hiện tự động thông báo nâng cấp và chuyển tiếp sang `scripts/deploy_port7729.sh`.

---

## 2. Triển Khai Sản Xuất Bằng Podman Compose

Sao chép `tyyoj-infra/.env.production.example` sang `.env.production`, điền secrets mạnh và chạy script triển khai chuẩn:

```bash
cd "$TYYOJ_ROOT/tyyoj-infra"
cp .env.production.example .env.production && chmod 600 .env.production
# Ở lần triển khai đầu, điền secrets và INITIAL_OWNER_*; sau khi đã bootstrap lần đầu
# (`misc_config('initial_owner_bootstrapped') = 'true'`), INITIAL_OWNER_* được bỏ qua và có thể xóa:
./scripts/deploy_prod_port7729.sh
```

Hoặc điều phối trực tiếp qua `podman/podman-compose.prod.yml`:

```bash
podman network exists tyyoj-net-prod || podman network create tyyoj-net-prod
cd "$TYYOJ_ROOT/tyyoj-infra/podman"
podman-compose --env-file ../.env.production -f podman-compose.prod.yml up -d --build
```

### Thành Phần Chính
- **`nginx` (`tyyoj-nginx-prod`)**: Lắng nghe `7729:7729`, giữ nguyên `$http_host`, bật CSP `script-src 'self'`, phục vụ trực tiếp `/docs/`, `/static/`, `/logo.webp` và cache phản hồi KaTeX/Camo.
- **`tyyoj-backend-prod`**: Kết nối nội bộ PostgreSQL (`tyyoj_pg_data`) & Redis (`tyyoj_redis_data`), gắn volume `tyyoj_problems_data:/var/problems`, `tyyoj_media_data:/var/lib/tyyoj/media`, `tyyoj_avatars_data:/var/lib/tyyoj/media/avatars`, `tyyoj_cloudflared_data:/var/lib/tyyoj/cloudflared`, chạy với `TYYOJ_ENV=production`.
- **`tyyoj-ide-runner-prod`**: Dịch vụ HTTP Live IDE độc lập không đặc quyền (`cổng 8090`) trên mạng cô lập nội bộ `tyyoj-ide-net` (`internal: true`, `cap_drop: [ALL]`, `no-new-privileges: true`, `/work` `tmpfs`), xác thực bằng `IDE_RUNNER_SECRET` và không có truy cập mạng ngoài.
- **`tyyoj-judge-prod`**: Cô lập biên dịch/chấm bài bằng POSIX `rlimit`/`prlimit`, process group, đo RSS qua `/proc/<pid>/status`, `wait4` và gắn chung volume dữ liệu test `problems_data:/var/problems:ro,Z`.
- **`tyyoj-realtime-prod`, `tyyoj-media-prod` & `tyyoj-docs-prod`**: Các dịch vụ Node.js / tĩnh phi trạng thái dùng chung Redis `7.4` (`DB 0`) và báo cáo trường `environment: TYYOJ_ENV` trên `/health`.

---

## 3. Tự Khởi Động Qua Systemd Quadlet

Các unit tại `tyyoj-infra/podman/systemd/` bao gồm `install_systemd_quadlet.sh`, `tyyoj.network`, `tyyoj-*.volume`, `tyyoj-postgres.container`, `tyyoj-redis.container`, `tyyoj-backend.container`, `tyyoj-judge.container`, `tyyoj-realtime.container`, `tyyoj-media.container`, `tyyoj-docs.container` và `tyyoj-nginx.container.in`:

```bash
cd "$TYYOJ_ROOT/tyyoj-infra/podman/systemd"
./install_systemd_quadlet.sh
systemctl --user start \
  tyyoj-postgres.service tyyoj-redis.service tyyoj-backend.service \
  tyyoj-judge.service tyyoj-realtime.service tyyoj-media.service \
  tyyoj-docs.service tyyoj-nginx.service
```

---

## 4. Cô Lập Dữ Liệu Sản Xuất Tuyệt Đối Khi Kiểm Thử

Các kịch bản kiểm thử tự động **không bao giờ** chạy trực tiếp lên cơ sở dữ liệu sản xuất `tyyoj` hay thư mục `/var/*`:

1. **Hàng rào bảo vệ nhiều lớp (`test_all.sh` & `test_common.py`):**
   - Lập tức hủy với mã thoát `1` nếu `TYYOJ_ENV=production` hoặc `NODE_ENV=production`.
   - Lập tức hủy nếu `TYYOJ_DATABASE_URL` / `DATABASE_URL` trỏ tới bất kỳ database nào khác `tyyoj_test`.
   - Kiểm tra `GET $TYYOJ_BASE_URL/api/health` và tự hủy nếu máy chủ phản hồi `"environment": "production"`.
   - Bản thân `tyyoj-backend` từ chối khởi động nếu `TYYOJ_ENV=test` nhưng chuỗi kết nối trỏ về database `tyyoj`.
2. **Môi trường kiểm thử cô lập (`scripts/run_isolated_tests.sh`):**
   - Tạo mới hoàn toàn database tạm `tyyoj_test`, xóa sạch chỉ Redis DB `1` (`redis-cli -n 1 FLUSHDB`), tạo thư mục tạm `/tmp/tyyoj_test_*`, khởi chạy Nginx cô lập trên cổng `17729` (backend `:18000`, bridge `:19999`, realtime `:13000`, media `:18081`, container test `tyyoj-cloudflared-test`), chạy toàn bộ các suite kiểm thử và dọn sạch khi kết thúc.
   - Tệp compose cô lập toàn phần bằng Podman nằm tại `podman/podman-compose.test.yml` (`pg_test_data`, `redis_test_data`, `problems_test_data`, `media_test_data`, `cloudflared_test_data`).

---

## 5. Sao Lưu, Khôi Phục, Chuyển Đổi DB & Khởi Chạy Cục Bộ

```bash
cd "$TYYOJ_ROOT/tyyoj-infra"
./scripts/deploy_port7729.sh                     # Khởi chạy toàn bộ dịch vụ phát triển trên http://localhost:7729/
./scripts/backup_prod.sh                         # Tạo bản sao lưu pg_dump -Fc + volume nén zstd + SHA256SUMS tại ~/backups/tyyoj/
./scripts/restore_prod.sh <dir>                  # Xác minh SHA256SUMS và khôi phục DB + volume production
./scripts/rebaseline_sqlx_migrations.sh --yes    # Chuẩn hóa DB cũ (001..018) sang 001_consolidated_schema.sql
./scripts/test_all.sh                            # Kiểm tra zero-warning + chạy các suite kiểm thử cô lập
```

> **Nâng cấp cơ sở dữ liệu cũ (`001..018`):** Hãy sao lưu trước rồi chạy `./scripts/rebaseline_sqlx_migrations.sh --yes` trước khi triển khai backend hợp nhất. Xem [Hướng dẫn Triển khai Production — Chuyển Đổi Database Cũ](../PRODUCTION_SETUP.md#chuyển-đổi-database-cũ).
