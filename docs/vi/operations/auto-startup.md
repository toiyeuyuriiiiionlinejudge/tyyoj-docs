# Tự Khởi Động Toàn Hệ Thống & Phục Hồi Sau Khởi Động Lại

Tài liệu này hướng dẫn cấu hình **Toi Yêu Yuri Online Judge (`TYYOJ`)** tự động khởi động ổn định sau mỗi lần máy chủ khởi động lại (reboot) hoặc phục hồi nguồn điện bằng `systemd` và Podman rootless.

---

## 1. Kiến Trúc & Thứ Tự Khởi Động

Cả hai chế độ triển khai (Podman production gia cố bảo mật qua `podman/podman-compose.prod.yml` và chế độ phát triển lai qua `deploy_port7729.sh`) đều được điều phối theo đúng thứ tự phụ thuộc bởi mẫu `tyyoj-infra/systemd/tyyoj-stack.service.in` (được render tới `~/.config/systemd/user/tyyoj-stack.service` hoặc `/etc/systemd/system/tyyoj-stack.service`) và `tyyoj-infra/scripts/stack_autostart.sh`:

```text
1. Mạng máy chủ & Podman Socket sẵn sàng (`network-online.target` / `podman.socket`)
         │
         ▼
2. Tầng Dữ Liệu (`postgresql` + `redis` — kiểm tra bằng `pg_isready` & `redis-cli ping`)
         │
         ▼
3. Dịch Vụ Lõi (`tyyoj-backend` :8000 / bridge :9999 -> `tyyoj-realtime` :3000, `tyyoj-media` :8081, `tyyoj-docs`, `tyyoj-judge`)
         │
         ▼
4. Cổng Ingress Hợp Nhất (`tyyoj-nginx` cổng 7729 — xác minh `curl -fsS http://127.0.0.1:7729/api/health`)
         │
         ▼
5. Tunnel Tùy Chọn (`tyyoj-cloudflared` — chỉ khởi chạy khi `cloudflared_config.enabled = true`, gắn đúng mạng Podman của `tyyoj-nginx` với `--restart=unless-stopped`)
```

Các thông số phục hồi mặc định trong `tyyoj-stack.service`:
- `Restart=on-failure` và `RestartSec=5s` để tự thử lại khi gặp lỗi nhất thời.
- `TimeoutStartSec=180` đủ thời gian cho PostgreSQL/Redis phục hồi sau mất điện đột ngột.
- `ExecStartPost=/usr/bin/curl -fsS --retry 15 --retry-delay 2 http://127.0.0.1:7729/api/health`.

---

## 2. Cài Đặt Nhanh (`install_autostart.sh`)

### Chế Độ Rootless `systemd --user` + Linger (Khuyến Nghị Mặc Định)

Cho phép các container Podman rootless và dịch vụ của người dùng tự khởi chạy ngay khi máy chủ bật nguồn mà không cần đăng nhập SSH trước. Mọi script tự động nhận diện thư mục gốc workspace (`$TYYOJ_ROOT`) theo vị trí chạy và hỗ trợ chỉ định tường minh qua `TYYOJ_ROOT=/opt/tyyoj` hoặc tham số `--root-dir <path>`:

```bash
export TYYOJ_ROOT=/path/to/tyyoj   # Tùy chọn; tự động nhận diện khi chạy từ trong workspace
cd "$TYYOJ_ROOT/tyyoj-infra"
./scripts/install_autostart.sh --dry-run   # Xem trước unit & kiểm tra cú pháp systemd
./scripts/install_autostart.sh             # Bật linger, podman.socket & kích hoạt tyyoj-stack.service

# Xem trước hoặc cài đặt cho workspace đặt tại đường dẫn tùy chỉnh (ví dụ /opt/tyyoj):
./scripts/install_autostart.sh --dry-run --root-dir /opt/tyyoj
TYYOJ_ROOT=/opt/tyyoj ./scripts/install_autostart.sh --dry-run
```

Nếu hệ thống yêu cầu quyền quản trị khi bật linger, hãy chạy dòng lệnh một bước được in ra màn hình:

```bash
sudo loginctl enable-linger "$USER"
```

Chỉ định tường minh chế độ production hoặc khởi động ngay dịch vụ:

```bash
./scripts/install_autostart.sh --user --mode prod --start
```

### Cài Đặt Toàn Hệ Thống (`--system`)

Cài đặt unit hệ thống tại `/etc/systemd/system/tyyoj-stack.service` (`WantedBy=multi-user.target`, chờ `network-online.target`, `postgresql.service` và `redis-server.service`):

```bash
cd "$TYYOJ_ROOT/tyyoj-infra"
sudo ./scripts/install_autostart.sh --system
# Hoặc truyền đường dẫn workspace tường minh:
sudo ./scripts/install_autostart.sh --system --root-dir /opt/tyyoj
```

---

## 3. Kiểm Tra Trạng Thái & Vận Hành

Chạy công cụ kiểm tra tổng hợp bất cứ lúc nào:

```bash
"$TYYOJ_ROOT/tyyoj-infra/scripts/check_autostart_status.sh"
```

Các lệnh kiểm tra trực tiếp `systemd` (dùng thêm `--user` cho chế độ mặc định, bỏ `--user` nếu cài `--system`):

```bash
systemctl --user status tyyoj-stack.service
systemctl --user is-enabled tyyoj-stack.service
loginctl show-user "$USER" -p Linger
journalctl --user -u tyyoj-stack.service -n 100 --no-pager
```

Kiểm thử khởi động lại mô phỏng không cần reboot máy thật:

```bash
systemctl --user restart tyyoj-stack.service
curl -fsS http://127.0.0.1:7729/api/health
```

---

## 4. An Toàn Dữ Liệu Khi Reboot: Khóa Bootstrap & Volume Bền Vững

- **Khóa Bootstrap `.env` Một Lần Duy Nhất**: Khi `misc_config.initial_owner_bootstrapped = 'true'` đã được ghi trong PostgreSQL (hoặc đã có tài khoản owner), mọi lần tự khởi động lại đều **tuyệt đối bỏ qua** `--seed-only` và không bao giờ ghi đè mật khẩu hay thông tin owner.
- **Không Bao Giờ Xóa Volume**: `stack_autostart.sh start` giữ nguyên các volume dữ liệu (`tyyoj_pg_data`, `tyyoj_redis_data`, `tyyoj_problems_data`, `tyyoj_media_data`, `tyyoj_avatars_data`, `tyyoj_cloudflared_data`) với `--no-build`, và `ExecStop` không bao giờ gọi `down -v` hay xóa volume.

---

## 5. Xử Lý Sự Cố Thường Gặp

| Hiện tượng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Sau khi reboot dịch vụ chưa chạy cho tới khi đăng nhập | Chưa bật `linger` (`Linger=no`) | Chạy `sudo loginctl enable-linger "$USER"` rồi kiểm tra lại bằng `check_autostart_status.sh` |
| `tyyoj-cloudflared` không nối tới `tyyoj-nginx:7729` | Sai mạng Podman sau khi tạo lại container Nginx | Chạy `systemctl --user restart tyyoj-stack.service` hoặc lưu/bật lại tại **Quản trị -> Cloudflared** |
| Lỗi xung đột cổng `7729` | Tiến trình Nginx cũ bên ngoài đang giữ cổng | Dừng tiến trình cũ (`sudo nginx -s stop`) trước khi khởi chạy service |
| Dịch vụ quá thời gian khởi động lúc máy khởi động chậm | PostgreSQL/Redis phục hồi đĩa lâu | Xem nhật ký `journalctl --user -u tyyoj-stack.service -n 100 --no-pager` để kiểm tra tình trạng DB |

---

## 6. Gỡ Bỏ Sạch Sẽ (`uninstall_autostart.sh`)

Tắt và gỡ bỏ unit tự khởi động mà **không** dừng dịch vụ đang chạy hay xóa dữ liệu cơ sở dữ liệu / volume Podman:

```bash
"$TYYOJ_ROOT/tyyoj-infra/scripts/uninstall_autostart.sh"
```

Thêm `--stop` nếu muốn dừng luôn `tyyoj-stack.service` (các volume dữ liệu vẫn được bảo toàn nguyên vẹn):

```bash
"$TYYOJ_ROOT/tyyoj-infra/scripts/uninstall_autostart.sh" --stop
```
