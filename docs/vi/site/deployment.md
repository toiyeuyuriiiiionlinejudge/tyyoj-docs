# Điều Phối Podman (:7729) & Kiến Trúc Triển Khai

> Cài đặt nhanh chỉ với 1 dòng lệnh HTTPS:
> `curl -fsSL https://raw.githubusercontent.com/toiyeuyuriiiiionlinejudge/tyyoj-installer/main/install.sh | bash`

TYYOJ sử dụng kiến trúc container **Podman rootless** cho cả môi trường vận hành chính thức, Live IDE cô lập và container `tyyoj-cloudflared` — tuyệt đối không phụ thuộc Docker.

> Để xem hướng dẫn chi tiết triển khai máy chủ thực tế (`.env.production`, đổi thương hiệu, SEO và sao lưu), xem [Hướng dẫn Triển khai Production](../PRODUCTION_SETUP.md) và [Tham chiếu `.env.production`, Thương hiệu & SEO](env-branding-seo.md).

---

## 1. Cổng Ingress Mặc Định `7729`

Mọi lưu lượng HTTP/WebSocket hợp nhất sau cổng Nginx **`7729`**:

| Môi trường | URL Ingress | Compose / Script | Cơ sở dữ liệu | Redis DB |
|---|---|---|---|---|
| Product Dựng Sẵn (Podman) | `http://127.0.0.1:${TYYOJ_HTTP_PORT:-7729}/` | `podman-compose.prebuilt.yml` / `scripts/deploy_prebuilt.sh` (`tyyoj`) | `tyyoj` | `0` |
| Sản xuất (Từ mã nguồn) | `http://localhost:7729/` | `podman/podman-compose.prod.yml` / `scripts/deploy_prod_port7729.sh` (`tyyoj-infra`) | `tyyoj` | `0` |
| Phát triển cục bộ | `http://localhost:7729/` | `scripts/deploy_port7729.sh` | `tyyoj` | `0` |
| Kiểm thử cô lập CI | `http://127.0.0.1:17729/` | `cargo test` & `npm test` | `tyyoj_test` | `1` |

> **Bản Product vs. Mã nguồn:** Dùng `tyyoj` (`./scripts/deploy_prebuilt.sh`) để triển khai nhanh không cần cài Rust. Để tự biên dịch Rust và chạy bộ kiểm thử `:17729` unit tests, xem [**`tyyoj-docs-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src).

---

## 2. Triển Khai Sản Xuất Bằng Podman Compose

Thực hiện [hướng dẫn production](../PRODUCTION_SETUP.md) từ tài khoản triển khai. Tạo `.env.production` một lần. Script kiểm tra cấu hình, build frontend, chuẩn bị mạng và volume, chạy migration và seed trước khi mở ingress. Chạy trực tiếp `podman-compose up` bỏ qua các bước bootstrap của script.

### Thành Phần Chính
- **`nginx` (`tyyoj-nginx-prod`)**: Lắng nghe `127.0.0.1:${TYYOJ_HTTP_PORT:-7729}:7729`, bật CSP `script-src 'self'`, phục vụ tệp tĩnh nén sẵn `.gz` tại `/assets/` (`gzip_static on`), `/docs/`, đồng thời proxy HTML SSR, `/branding/`, `/robots.txt`, `/sitemap.xml`, `/site.webmanifest` và `/api/` qua `backend_api`.
- **`tyyoj-backend-prod`**: Kết nối nội bộ PostgreSQL (`tyyoj_pg_data`) & Redis (`tyyoj_redis_data`), nén phản hồi HTTP bằng Brotli/Gzip, nhúng sẵn dữ liệu khởi tạo SSR ẩn danh (`<script id="tyyoj-ssr-data" type="application/json">`) kèm preload theo Vite manifest, đệm Redis danh mục công khai và tự xóa cache khi có thay đổi; gắn volume `tyyoj_problems_data:/var/problems`, `tyyoj_media_data:/var/lib/tyyoj/media`, `tyyoj_avatars_data:/var/lib/tyyoj/media/avatars`, `tyyoj_cloudflared_data:/var/lib/tyyoj/cloudflared`, chạy với `TYYOJ_ENV=production`.
- **`tyyoj-ide-runner-<name>` (Container Quản Trị 1-1)**: Tạo động qua **Quản trị → Máy chấm & IDE Runners** (`0` runner mặc định khi mới cài). Mỗi container là một sandbox Live IDE độc lập (`cổng 8090`) trên mạng cô lập `tyyoj-ide-net` (`internal: true`, `cap_drop: [ALL]`, `no-new-privileges: true`) kèm giới hạn CPU/RAM/PIDs/Concurrency riêng và cân bằng tải ít tải nhất + xoay vòng + tự chuyển dự phòng khi lỗi.
- **`tyyoj-judge-<name>` (Container Quản Trị 1-1)**: Tạo động từng máy chấm qua **Quản trị → Máy chấm & Ngôn ngữ** (`0` máy chấm mặc định khi mới cài), chạy cô lập bằng POSIX `rlimit`/`prlimit`, `wait4`, giới hạn tài nguyên tùy chỉnh và mount `problems_data:/var/problems:ro`. Được giữ nguyên và tự động nâng cấp image khi chạy `./update.sh`.
- `tyyoj-realtime-prod` và `tyyoj-media-prod` chạy Node.js. `tyyoj-docs-prod` dùng Nginx tĩnh. Ingress phục vụ `/docs/` từ thư mục `tyyoj-docs/docs` gắn chỉ đọc.

---

## 3. Systemd và Compose

Dùng [dịch vụ tyyoj-stack](../operations/auto-startup.md) ở chế độ `prod` sau lần triển khai đầu tiên. Các Quadlet riêng thiếu IDE runner và dùng cùng cổng với Compose. Chỉ chạy một bộ điều phối trên mỗi máy.

---

## 4. Lược Đồ Database & Chính Sách Kiểm Chứng

Các máy cài mới chạy duy nhất một tệp migration hợp nhất (`001_initial_schema.sql`), đồng thời tự khởi tạo tài khoản `owner` và bộ ngôn ngữ lập trình mặc định.

Kiểm thử tự động tiêu chuẩn:
- Rust (`cargo test`, `cargo clippy --all-targets --all-features -- -D warnings`, `RUSTDOCFLAGS="-D warnings" cargo doc --no-deps`) kiểm tra kiểu dữ liệu dùng chung, SSR SEO/thương hiệu, phân quyền và sandbox.
- Frontend (`npx tsc --noEmit`, `npx eslint . --max-warnings=0`, `npm test`, `npm run build`) kiểm tra an toàn TypeScript, đóng gói 100% nội bộ không CDN ngoài và giao diện React.

Dùng `./scripts/deploy_prebuilt.sh` (hoặc `./update.sh` sau khi `git pull`) trong `tyyoj` cho bản Product dựng sẵn, hoặc `./scripts/deploy_prod_port7729.sh` (và `./update.sh` trong `tyyoj-src`) khi tự biên dịch từ mã nguồn. Đọc kỹ [Hướng dẫn Triển khai Production](../PRODUCTION_SETUP.md) trước khi khôi phục dữ liệu.
