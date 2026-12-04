# Hướng Dẫn Gia Cố Podman & Máy Chủ

`TYYOJ` sử dụng **Podman rootless** (`podman-compose` / systemd Quadlets) làm nền tảng chuẩn cho toàn bộ ngăn xếp dịch vụ, Live IDE sandbox và container `tyyoj-cloudflared`.

## 1. Gia Cố Container Sandbox & Cloudflared
Khi chạy mã qua `POST /api/v2/ide/run`, `tyyoj-backend/src/ide_runner.rs` áp đặt các cờ cô lập nghiêm ngặt:
- `--network=none`: Cấm hoàn toàn mọi kết nối mạng.
- `--read-only`: Hệ thống tệp gốc chỉ đọc, chỉ cho phép ghi tại `/work:rw`.
- `--cap-drop=ALL` & `--security-opt=no-new-privileges`: Tước toàn bộ quyền kernel và chặn nâng quyền `setuid`/`setgid`.
- `--pids-limit=32`, `--memory == --memory-swap`, `--cpus=1.0`, `--user 65534:65534`.

Tương tự, `tyyoj-backend` khởi tạo `tyyoj-cloudflared` với `--cap-drop=ALL`, `--security-opt=no-new-privileges`, `--read-only`, `--restart=unless-stopped`, mount cấu hình `:ro` và mặc định chỉ trỏ nội bộ vào `http://tyyoj-nginx:7729`.

## 2. Quyền Hạn Hệ Thống Tệp & Socket Máy Chủ
- **Rootless Podman**: Chạy dưới user thường kết hợp systemd Quadlet, không mount Podman socket vào các container không tin cậy.
- **Thư mục bài tập, Media, Avatar & Cloudflared**: Lưu trữ tại `/var/lib/tyyoj/problems` (`TYYOJ_PROBLEMS_DIR`), `/var/lib/tyyoj/media` (`TYYOJ_MEDIA_DIR`), `/var/lib/tyyoj/media/avatars` (`TYYOJ_AVATARS_DIR`), và `/var/lib/tyyoj/cloudflared` (`TYYOJ_CLOUDFLARED_DIR`), thuộc sở hữu riêng user `tyyoj` (quyền `0750` cho problems/media/avatars; quyền `0700` thư mục và `0600` tệp bên trong cho `/var/lib/tyyoj/cloudflared`).
- **Dọn vùng đệm tải lên**: `/tmp/tyyoj_uploads` lưu các chunk tạm trước khi kiểm tra SHA-256 và được quét dọn tự động mỗi 300 giây.

## 3. Tách Biệt Môi Trường & Bí Mật Sản Xuất
Luôn thiết lập rõ biến `TYYOJ_ENV=production` tách biệt khỏi môi trường `development` và `test`:
- `TYYOJ_DATABASE_URL`: Mật khẩu mạnh qua `127.0.0.1` hoặc mạng nội bộ `tyyoj-net` / `tyyoj-net-prod`; bộ kiểm thử chỉ được phép kết nối vào database `tyyoj_test`.
- `TYYOJ_REDIS_URL`: Dữ liệu vận hành sử dụng Redis (`7.4`) DB `0`, kiểm thử cô lập sử dụng Redis DB `1`.
- `TYYOJ_SESSION_SECRET`, `TYYOJ_JWT_SECRET`, `TYYOJ_BRIDGE_AUTH_KEY`, `CAMO_KEY`, `TYYOJ_INTERNAL_BROADCAST_SECRET`, `TYYOJ_CLOUDFLARED_ENCRYPTION_KEY`: Bắt buộc dùng chuỗi hex bí mật ngẫu nhiên tối thiểu 64 ký tự cho mỗi lần triển khai (`openssl rand -hex 32`).
