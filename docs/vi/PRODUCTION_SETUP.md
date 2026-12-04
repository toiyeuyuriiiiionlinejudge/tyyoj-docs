# Hướng dẫn Triển khai Production — Toi Yêu Yuri Online Judge (TYYOJ)

> Tài liệu này hướng dẫn triển khai TYYOJ trên máy chủ Linux thực tế bằng **Podman không cần quyền root (rootless)** trên cổng `7729`.
> Để phát triển cục bộ và chạy kiểm thử cô lập, xem [Triển khai Podman (:7729) & Cô lập Test](site/deployment.md).

---

## Mục lục

1. [Thông số máy chủ & Chuẩn bị Kernel](#1-thông-số-máy-chủ--chuẩn-bị-kernel)
2. [Cài đặt Podman, Socket Rootless & Firewall](#2-cài-đặt-podman-socket-rootless--firewall)
3. [Clone Repository, Tạo Secrets & Bootstrap](#3-clone-repository-tạo-secrets--bootstrap)
4. [Truy cập Công khai: Cloudflare Tunnel (A) hoặc Reverse Proxy trực tiếp (B)](#4-truy-cập-công-khai)
5. [Mở rộng Worker Chấm Từ Xa](#5-mở-rộng-worker-chấm-từ-xa)
6. [Systemd Quadlet, Sao lưu, Nâng cấp & Xử lý sự cố](#6-systemd-quadlet-sao-lưu-nâng-cấp--xử-lý-sự-cố)

---

## 1. Thông số máy chủ & Chuẩn bị Kernel

### Phân loại cấu hình phần cứng

| Mức độ | vCPU | RAM | NVMe | Phù hợp cho |
|--------|------|-----|------|-------------|
| Tối thiểu | 2 | 4 GB | 40 GB | Cá nhân / kỳ thi nhỏ |
| Tiêu chuẩn | 4 | 8 GB | 80 GB | Đến ~500 người dùng đồng thời |
| Lớn | 8 | 16 GB | 200 GB | Đa kỳ thi, lưu lượng cao |
| Chỉ máy chấm | 4 | 8 GB | 40 GB | Node chấm từ xa độc lập |

> **[!NOTE]** Container `tyyoj-judge` sử dụng `SYS_PTRACE` + `SYS_ADMIN` cho sandbox `cptbox`.
> Hãy chạy `tyyoj-judge` trên **máy chủ hoặc VM riêng biệt** khi yêu cầu mức độ cô lập bảo mật tối đa.

### Yêu cầu Kernel & cgroup v2

```bash
# Kernel tối thiểu: 5.15 LTS (bắt buộc cgroup v2)
uname -r

# Xác nhận cgroup v2 đang hoạt động
mount | grep cgroup2
# Kết quả mong đợi: cgroup2 on /sys/fs/cgroup type cgroup2 ...

# Nếu chưa kích hoạt, thêm vào /etc/default/grub:
# GRUB_CMDLINE_LINUX="systemd.unified_cgroup_hierarchy=1"
# Sau đó: sudo update-grub && sudo reboot
```

### Tinh chỉnh sysctl khuyến nghị

```bash
# /etc/sysctl.d/99-tyyoj.conf
sudo tee /etc/sysctl.d/99-tyyoj.conf >/dev/null <<'EOF'
# Hiệu năng mạng
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_fin_timeout = 15

# File descriptor
fs.file-max = 1048576
fs.inotify.max_user_watches = 524288

# Virtual memory
vm.overcommit_memory = 1
vm.swappiness = 10
EOF

sudo sysctl --system
```

---

## 2. Cài đặt Podman, Socket Rootless & Firewall

### Cài đặt Podman, podman-compose & Công cụ

```bash
# Fedora / RHEL 9+
sudo dnf install -y podman podman-compose zstd curl git jq

# Ubuntu 22.04+ / Debian 12+
sudo apt-get update && sudo apt-get install -y podman python3-podman-compose zstd curl git jq
```

### Cấu hình Podman Rootless & User Socket

```bash
# Bật lingering cho user triển khai để container tiếp tục chạy sau khi đăng xuất
sudo loginctl enable-linger "$USER"

# Kiểm tra ánh xạ subuid/subgid
grep "^$USER:" /etc/subuid   # Mong đợi: $USER:100000:65536
grep "^$USER:" /etc/subgid

# Nếu chưa có, cấp dải subuid/subgid và migrate:
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 "$USER"
podman system migrate

# Bật và xác minh Podman API socket cho user (mặc định với deploy rootless)
systemctl --user enable --now podman.socket
systemctl --user status podman.socket --no-pager
ls -la "/run/user/$(id -u)/podman/podman.sock"

# Tùy chọn Podman API socket mức hệ thống (chỉ khi chạy Compose với rootful)
# sudo systemctl enable --now podman.socket
# ls -la /run/podman/podman.sock
```

> **[!NOTE]** **Socket Podman Rootless và Rootful cho Web UI Auto-Provisioning:**
> Cả **Admin → Judges** (`tyyoj-judge-<name>`) và **Admin → Cloudflared** (`tyyoj-cloudflared`) giao tiếp với Podman qua socket được mount vào `tyyoj-backend` (`CONTAINER_HOST=unix:///run/podman/podman.sock`).
> - **Rootless (mặc định):** Bật `systemctl --user enable --now podman.socket` và giữ `TYYOJ_PODMAN_SOCK=/run/user/1000/podman/podman.sock` (hoặc `/run/user/$(id -u)/podman/podman.sock`).
> - **Rootful:** Bật `sudo systemctl enable --now podman.socket` và đặt `TYYOJ_PODMAN_SOCK=/run/podman/podman.sock` trong `.env` / `.env.production`.
> `podman-compose.yml` và `podman-compose.prod.yml` mount `${TYYOJ_PODMAN_SOCK}` vào `/run/podman/podman.sock` kèm `security_opt: [label=disable]` và dùng client `podman-remote` tích hợp sẵn trong `Containerfile.backend`.

### Cấu hình Registry

```bash
# Thiết lập registry mặc định (tất cả base image kéo từ docker.io; tài nguyên ứng dụng không dùng CDN ngoài)
mkdir -p ~/.config/containers
cat > ~/.config/containers/registries.conf <<'EOF'
unqualified-search-registries = ["docker.io"]

[[registry]]
location = "docker.io"
EOF
```

### Quy tắc Firewall (`firewalld` / `ufw`)

```bash
# Lựa chọn 1: firewalld (RHEL / Fedora)
sudo firewall-cmd --permanent --add-port=7729/tcp
# Cho phép cổng TCP bridge 9999 CHỈ từ IP máy chấm từ xa tin cậy (thay JUDGE_IP)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="JUDGE_IP" port port="9999" protocol="tcp" accept'
sudo firewall-cmd --reload

# Lựa chọn 2: ufw (Ubuntu / Debian)
sudo ufw allow 7729/tcp
sudo ufw allow from JUDGE_IP to any port 9999 proto tcp
sudo ufw reload
```

> **[!IMPORTANT]** Không bao giờ mở cổng PostgreSQL (`5432`) hay Redis (`6379`) ra firewall máy chủ; `podman-compose.prod.yml` giữ cả hai hoàn toàn nội bộ trong mạng `tyyoj-net-prod`.

---

## 3. Clone Repository, Tạo Secrets & Bootstrap

### Clone tất cả 9 Repository

```bash
export TYYOJ_ROOT=/opt/tyyoj   # Hoặc /path/to/tyyoj
mkdir -p "$TYYOJ_ROOT" && cd "$TYYOJ_ROOT"

for repo in tyyoj tyyoj-docs tyyoj-shared tyyoj-backend tyyoj-judge \
            tyyoj-realtime tyyoj-frontend tyyoj-media tyyoj-infra; do
  git clone "https://github.com/toiyeuyuriiiiionlinejudge/${repo}.git"
done
```

### Tạo Secrets & Cấu hình `.env.production`

```bash
cd "$TYYOJ_ROOT/tyyoj-infra"

# Sao chép file mẫu sang .env.production
cp .env.production.example .env.production

# Tự động tạo các chuỗi bí mật 64 ký tự hex (256-bit) độc lập
for var in TYYOJ_SESSION_SECRET TYYOJ_JWT_SECRET TYYOJ_BRIDGE_AUTH_KEY \
           TYYOJ_INTERNAL_BROADCAST_SECRET TYYOJ_CLOUDFLARED_ENCRYPTION_KEY CAMO_KEY; do
  secret=$(openssl rand -hex 32)
  sed -i "s|REPLACE_WITH_openssl_rand_-hex_32|${secret}|1" .env.production
done

# Đặt mật khẩu PostgreSQL mạnh
DB_PASS=$(openssl rand -hex 24)
sed -i "s|CHANGE_ME_STRONG_DB_PASSWORD|${DB_PASS}|g" .env.production

# Đặt tên miền công khai của bạn (không có dấu / ở cuối)
sed -i "s|https://your-domain.example.com|https://TENDOMAIN.VN|g" .env.production

# Đặt thông tin tài khoản chủ hệ thống (mật khẩu BẮT BUỘC >= 12 ký tự; khuyến nghị >= 16)
sed -i "s|INITIAL_OWNER_USERNAME=admin|INITIAL_OWNER_USERNAME=ten_tai_khoan|" .env.production
sed -i "s|INITIAL_OWNER_EMAIL=admin@your-domain.example.com|INITIAL_OWNER_EMAIL=email@cua-ban.vn|" .env.production
sed -i "s|INITIAL_OWNER_PASSWORD=CHANGE_ME_TO_A_VERY_STRONG_PASSWORD_min16chars|INITIAL_OWNER_PASSWORD=MatKhauManhTren12KyTu!|" .env.production

chmod 600 .env.production
```

> **[!NOTE]** Lưu ý chuỗi kết nối Database & Redis trong `.env.production`:
> `.env.production.example` mặc định dùng `TYYOJ_DATABASE_URL=postgres://tyyoj:...@localhost:5432/tyyoj` và `TYYOJ_REDIS_URL=redis://127.0.0.1:6379/0` cho công cụ chạy trên host. Bên trong `podman/podman-compose.prod.yml`, các container tự động kết nối tới `@postgres:5432/tyyoj` và `redis://redis:6379/0` bằng `${TYYOJ_PG_PASSWORD}`. Nếu bạn chạy `tyyoj-backend` trong container đọc trực tiếp `.env.production` (hoặc Quadlet), hãy đổi `@localhost` thành `@postgres` (hoặc `@tyyoj-postgres`), `127.0.0.1` thành `redis` (hoặc `tyyoj-redis`), và luôn giữ `TYYOJ_ENV=production`.

> **[!IMPORTANT]** Khóa Bootstrap `.env` Nghiêm Ngặt Một Lần Duy Nhất:
> Các biến `INITIAL_OWNER_USERNAME`, `INITIAL_OWNER_EMAIL` và `INITIAL_OWNER_PASSWORD` (cũng như biến cũ `ADMIN_*`) chỉ được đọc **duy nhất một lần** bên trong transaction PostgreSQL có khóa `misc_config('initial_owner_bootstrapped') = 'true'` HOẶC `EXISTS(SELECT 1 FROM users WHERE admin_tier = 'owner')`. Sau khi khởi tạo xong, mọi lần khởi động lại container hay chạy `--seed-only` đều bỏ qua thông tin `.env` — tuyệt đối không tạo lại tài khoản đã đổi tên/xóa và không đặt lại mật khẩu đã thay đổi. Bạn có thể xóa `INITIAL_OWNER_*` khỏi `.env.production` sau lần triển khai đầu tiên.

> **[!CAUTION]** Không bao giờ commit file `.env.production` vào Git. File này đã được gitignore trên toàn bộ các kho mã nguồn.

### Build Image & Triển khai lần đầu

```bash
cd "$TYYOJ_ROOT/tyyoj-infra/scripts"
chmod +x deploy_prod_port7729.sh backup_prod.sh restore_prod.sh

./deploy_prod_port7729.sh
```

Script `./deploy_prod_port7729.sh` thực hiện tuần tự các bước:
1. Kiểm tra `TYYOJ_ENV=production` và xác thực toàn bộ secrets (từ chối nếu còn placeholder `REPLACE_WITH` hoặc `CHANGE_ME`; `INITIAL_OWNER_*` chỉ bắt buộc khi database chưa từng bootstrap `owner`).
2. Build `dist/` cho frontend và các image Podman, tạo mạng `tyyoj-net` / `tyyoj-net-prod` cùng các named volume (`tyyoj_pg_data`, `tyyoj_redis_data`, `tyyoj_problems_data`, `tyyoj_media_data`, `tyyoj_avatars_data`, `tyyoj_cloudflared_data`).
3. Khởi động PostgreSQL (`17-alpine`) và Redis (`7.4-alpine`), chờ đến khi `healthy`.
4. Áp dụng các bản di trú SQLx nhúng sẵn (`001_consolidated_schema.sql` và `002_admin_user_profile_management.sql`, qua `sqlx::migrate!("./migrations")`) với `--migrate-only`.
5. Chạy `--seed-only`: tạo tài khoản chủ hệ thống ban đầu đúng một lần (`INITIAL_OWNER_*` + `misc_config('initial_owner_bootstrapped') = 'true'`), danh sách ngôn ngữ mặc định và các mục điều hướng nền — **tuyệt đối không tạo user mẫu, bài tập mẫu hay kỳ thi mẫu**.
6. Khởi chạy toàn bộ stack `podman-compose.prod.yml` trên cổng `7729`.

### Kiểm tra stack

```bash
# Xem tất cả container đang chạy
podman ps --filter "name=tyyoj-" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Kiểm tra health endpoint
curl -s http://localhost:7729/api/v2/health | jq .

# Xem log backend
podman logs tyyoj-backend-prod --tail 50
```

---

## 4. Truy cập Công khai

TYYOJ lắng nghe trên `127.0.0.1:7729` (và cổng `7729` trong mạng Podman). Bạn có thể mở HTTPS công khai qua **Lựa chọn A (Cloudflare Tunnel)** hoặc **Lựa chọn B (Reverse Proxy TLS trực tiếp)**.

### Lựa chọn A — Cloudflare Tunnel (`cloudflared` Web UI)

Cloudflare Tunnel cung cấp TLS miễn phí, chống DDoS và ẩn hoàn toàn IP thật của máy chủ mà không cần mở cổng `80`/`443`.

1. **Tạo Tunnel** trên Cloudflare Zero Trust dashboard và sao chép Tunnel Token (hoặc tệp JSON chứng thực + Tunnel ID).
2. **Đăng nhập TYYOJ** bằng tài khoản `owner` tại `http://localhost:7729`.
3. **Mở Admin → Cloudflared** (`/admin?tab=cloudflared`).
4. Nhập **Tunnel Token** (hoặc JSON credentials), kiểm tra quy tắc ingress mặc định trỏ về `http://tyyoj-nginx:7729` (trên mạng `tyyoj-net-prod` / `tyyoj-net`), rồi nhấn **Lưu & Khởi động Tunnel**.

> **[!TIP]** **Mã hóa khi lưu trữ:** Tunnel token và JSON chứng thực được mã hóa trong PostgreSQL bằng **HMAC-SHA256 CTR + Encrypt-then-MAC** dùng khóa `TYYOJ_CLOUDFLARED_ENCRYPTION_KEY` / `TYYOJ_SESSION_SECRET`. API không bao giờ trả khóa gốc ra ngoài và tự động che (`[REDACTED]`) trong `/logs`.

> **[!IMPORTANT]** **Yêu cầu `podman.socket` khi backend chạy trong container:**
> Tính năng tự động khởi tạo từ Web UI dùng `podman` (`podman-remote` trong `Containerfile.backend`) qua `/run/podman/podman.sock` (`CONTAINER_HOST=unix:///run/podman/podman.sock`) để điều khiển `tyyoj-cloudflared` và các worker `tyyoj-judge-*`.
> - Nếu `tyyoj-backend` chạy trực tiếp trên **host**, lệnh `podman` luôn sẵn sàng.
> - Nếu `tyyoj-backend` chạy **trong Compose** (`podman-compose.yml` / `podman-compose.prod.yml`), hãy bật `podman.socket` trên host (rootless `/run/user/$(id -u)/podman/podman.sock` hoặc rootful `/run/podman/podman.sock` qua `TYYOJ_PODMAN_SOCK`) và mount vào container backend với `security_opt: [label=disable]`.
> - Nếu không mount socket, hãy dùng nút **Export `config.yml`** trong Web UI (hoặc lấy tại `/var/lib/tyyoj/cloudflared/config.yml`) và chạy `cloudflared` trực tiếp bằng Podman / systemd Quadlet gắn vào mạng `tyyoj-net-prod` trỏ tới `http://tyyoj-nginx:7729`:
> ```bash
> podman run -d --name tyyoj-cloudflared \
>   --restart=unless-stopped --cap-drop=ALL --security-opt=no-new-privileges --read-only \
>   --network tyyoj-net-prod \
>   -v tyyoj_cloudflared_data:/etc/cloudflared:ro,Z \
>   -e TUNNEL_TOKEN="CLOUDFLARE_TUNNEL_TOKEN_CUA_BAN" \
>   docker.io/cloudflare/cloudflared:latest tunnel --no-autoupdate run
> ```

### Lựa chọn B — Reverse Proxy TLS trực tiếp (Host Nginx & Caddy 2)

Nếu bạn tự quản lý chứng chỉ TLS trên máy chủ (ví dụ Let's Encrypt):

#### Cách B1: Host Nginx + Certbot

```nginx
# /etc/nginx/conf.d/tyyoj.conf
server {
    listen 80;
    server_name tendomain.vn;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name tendomain.vn;

    ssl_certificate     /etc/letsencrypt/live/tendomain.vn/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tendomain.vn/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    # Khớp giới hạn upload chunk/media 256 MB của TYYOJ + phần dư header
    client_max_body_size 260M;

    # Nâng cấp WebSocket cho Socket.IO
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
sudo nginx -t && sudo certbot --nginx -d tendomain.vn && sudo systemctl reload nginx
```

#### Cách B2: Caddy 2 (HTTPS tự động)

```caddyfile
# /etc/caddy/Caddyfile
tendomain.vn {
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

## 5. Mở rộng Worker Chấm Từ Xa

Mỗi worker `tyyoj-judge` kết nối về `tyyoj-backend` qua cổng TCP bridge `9999`. Vì `tyyoj-infra/podman/Containerfile.judge` biên dịch cả `tyyoj-shared` và `tyyoj-judge`, bạn bắt buộc phải clone **đủ cả 3 kho mã nguồn** vào cùng một thư mục cha.

### Tự khởi chạy cục bộ & Triển khai Node Chấm Từ Xa

1. **Tạo máy chấm trong Web UI**: Vào **Admin → Judges** (`/admin?tab=judges`), chọn **Tạo máy chấm mới** và giữ tùy chọn **Tự động khởi chạy container Podman cục bộ** để tự động bật `tyyoj-judge-<name>` qua `podman.socket` bằng image `localhost/tyyoj-judge:latest` cùng network và volume `problems_data` được dò tự động.
2. **Khởi chạy thủ công & Chẩn đoán**: Nếu chưa bật socket hoặc chưa có image, bản ghi DB vẫn được lưu và hộp thoại sẽ hiển thị trạng thái **Cần khởi chạy thủ công**, thông báo lỗi cụ thể, nút **Thử khởi chạy lại** (`POST /api/v2/admin/judges/:id/provision-container`) và lệnh `podman run` có `--network=host`.
3. **Giới hạn cổng `9999`**: Trên máy chủ chính, cấu hình firewall chỉ cho phép kết nối tới cổng `9999/tcp` từ IP của các node chấm tin cậy.
4. **Clone, đồng bộ dữ liệu bài tập, build & chạy** trên máy chấm cục bộ hoặc từ xa:

```bash
# 1. Clone đủ 3 repository bắt buộc vào cùng thư mục workspace
mkdir -p ~/tyyoj-judge-node && cd ~/tyyoj-judge-node
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-shared.git
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-judge.git
git clone https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-infra.git

# 2. Build từ thư mục workspace cha với tag đầy đủ `localhost/tyyoj-judge:latest`
podman build -f tyyoj-infra/podman/Containerfile.judge -t localhost/tyyoj-judge:latest .

# 3. Đồng bộ /var/problems (qua rsync/NFS/volume chỉ đọc) rồi khởi chạy:
# Khi chạy thủ công trên cùng máy chủ, dùng `--network=host` + `TYYOJ_BRIDGE_HOST=127.0.0.1`;
# trên node từ xa, đổi thành `-e TYYOJ_BRIDGE_HOST=IP_MAY_CHINH`.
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
  -e TYYOJ_BRIDGE_AUTH_KEY=BRIDGE_AUTH_KEY_CUA_BAN \
  -e TYYOJ_PROBLEMS_DIR=/var/problems \
  -v tyyoj_problems_data:/var/problems:ro \
  localhost/tyyoj-judge:latest
```

> **[!IMPORTANT]** Luôn truyền `TYYOJ_ENV=production`, mount thư mục testdata ở chế độ chỉ đọc (`:ro,Z`), và giới hạn cổng TCP bridge `9999` theo IP tin cậy.

---

## 6. Systemd Quadlet, Sao lưu, Nâng cấp & Xử lý sự cố

### Systemd Quadlet (Tự khởi động khi boot)

Các file Quadlet chính thức nằm tại `tyyoj-infra/podman/systemd/`:
- `install_systemd_quadlet.sh`
- `tyyoj.network` & `tyyoj-{pgdata,redisdata,problems,media,avatars,cloudflared}.volume`
- `tyyoj-postgres.container`, `tyyoj-redis.container`, `tyyoj-backend.container`, `tyyoj-judge.container`, `tyyoj-realtime.container`, `tyyoj-media.container`, `tyyoj-docs.container`, `tyyoj-nginx.container.in`

```bash
# Cài đặt các Quadlet unit vào ~/.config/containers/systemd/ (render @TYYOJ_ROOT@ tự động) và reload systemd user
cd "$TYYOJ_ROOT/tyyoj-infra/podman/systemd"
./install_systemd_quadlet.sh

# Khởi động các dịch vụ cốt lõi (WantedBy=default.target tự bật khi boot cùng linger)
systemctl --user start \
  tyyoj-postgres.service \
  tyyoj-redis.service \
  tyyoj-backend.service \
  tyyoj-judge.service \
  tyyoj-realtime.service \
  tyyoj-media.service \
  tyyoj-docs.service \
  tyyoj-nginx.service

# Kiểm tra trạng thái
systemctl --user status tyyoj-nginx.service tyyoj-backend.service --no-pager
```

### Sao lưu tự động (`backup_prod.sh`)

```bash
# Chạy sao lưu ngay lập tức
"$TYYOJ_ROOT/tyyoj-infra/scripts/backup_prod.sh"

# Lên lịch sao lưu hàng ngày lúc 03:00 (cron)
crontab -e
# Thêm:
# 0 3 * * * /path/to/tyyoj/tyyoj-infra/scripts/backup_prod.sh >> ~/logs/tyyoj-backup.log 2>&1
```

Bản sao lưu được lưu tại `~/backups/tyyoj/<YYYYMMDD_HHMMSS>/` (tùy chỉnh qua `TYYOJ_BACKUP_DIR`) gồm:
- `tyyoj_db_*.dump` — Dump PostgreSQL định dạng custom (`pg_dump -Fc`, tương thích `pg_restore`)
- `tyyoj_*.tar.zst` — Archive nén `zstd` của toàn bộ Podman volume bền vững (`pg_data`, `redis_data`, `problems_data`, `media_data`, `avatars_data`, `cloudflared_data`)
- `SHA256SUMS` — Mã kiểm tra toàn vẹn cho mọi tệp sao lưu
- Tự động xoay vòng giữ 7 ngày gần nhất (cấu hình qua `TYYOJ_BACKUP_RETENTION_DAYS`)

### Khôi phục từ bản sao lưu (`restore_prod.sh`)

```bash
# Kiểm tra SHA256SUMS, dừng app stack, khôi phục PostgreSQL + volume và khởi động lại
# CẢNH BÁO: TÁC VỤ PHÁ HỦY — thay thế toàn bộ database và volume production hiện tại
"$TYYOJ_ROOT/tyyoj-infra/scripts/restore_prod.sh" ~/backups/tyyoj/20260101_030000
```

### Chuyển Đổi Database Cũ

Các cơ sở dữ liệu cũ từng khởi tạo bằng chuỗi tệp migration `001`..`018` cần được chuẩn hóa lại (**rebaseline**) **một lần** trước khi chạy phiên bản dùng `001_consolidated_schema.sql`:

1. Tạo bản sao lưu an toàn trước (`./backup_prod.sh`).
2. Chạy script chuẩn hóa để đồng bộ bảng `_sqlx_migrations` và dọn dẹp các thành phần cũ đã loại bỏ (`profiles.language_id`, `comments.contest_id`, view `contest_participations`, các chỉ mục dư thừa `idx_organization_members_org_user` & `idx_contest_registrations_contest`, ràng buộc `contests_key_key`, và cột `problems.difficulty` đã thay bằng `problems.difficulty_rating`):

```bash
cd "$TYYOJ_ROOT/tyyoj-infra/scripts"
./rebaseline_sqlx_migrations.sh --yes
```

3. Tiếp tục nâng cấp chuẩn (`./deploy_prod_port7729.sh`). Cơ sở dữ liệu tạo mới hoàn toàn **không** cần bước này vì sẽ tự động chạy `001_consolidated_schema.sql`.

### Nâng cấp không ngừng dịch vụ (Tất cả 9 Repository)

```bash
cd "$TYYOJ_ROOT"

# 1. Pull cập nhật cho toàn bộ 9 repository (bao gồm tyyoj-docs)
for repo in tyyoj tyyoj-docs tyyoj-shared tyyoj-backend tyyoj-judge \
            tyyoj-realtime tyyoj-frontend tyyoj-media tyyoj-infra; do
  git -C "$repo" pull --ff-only
done

# 2. Build lại dist/ + image, áp dụng bản di trú SQLx hợp nhất và rolling-restart stack
cd tyyoj-infra/scripts
./deploy_prod_port7729.sh

# 3. Kiểm tra health
curl -s http://localhost:7729/api/v2/health | jq .
```

### Xử lý sự cố thường gặp

| Triệu chứng | Lệnh kiểm tra | Nguyên nhân có thể |
|-------------|---------------|---------------------|
| Container backend thoát | `podman logs tyyoj-backend-prod --tail 100` | Thiếu secret trong `.env.production`, sai chuỗi DB (`@postgres` vs `@localhost`), hoặc lỗi migration |
| Nginx `502 Bad Gateway` | `podman ps --filter name=tyyoj-` | `tyyoj-backend-prod`, `tyyoj-realtime-prod`, hoặc `tyyoj-docs-prod` chưa `healthy` |
| Postgres không khởi động | `podman logs tyyoj-postgres-prod --tail 100` | Sai nhãn SELinux `:Z` / quyền volume hoặc hỏng dữ liệu |
| Redis hết bộ nhớ (OOM) | `podman stats tyyoj-redis-prod` | Tăng giới hạn `memory` trong `podman-compose.prod.yml` |
| Máy chấm không kết nối được | `podman logs tyyoj-judge-prod --tail 100` | Sai `TYYOJ_BRIDGE_AUTH_KEY`, thiếu `--network=host` khi trỏ `127.0.0.1`, hoặc firewall chặn cổng TCP `9999` |
| Tự khởi chạy máy chấm lỗi | `podman image exists localhost/tyyoj-judge:latest` | Chưa bật/mount `podman.socket` (`TYYOJ_PODMAN_SOCK`) hoặc chưa build `localhost/tyyoj-judge:latest` (bấm **Thử khởi chạy lại** sau khi khắc phục) |
| Upload avatar / media lỗi | `podman logs tyyoj-backend-prod \| grep -i avatar` | Thiếu volume `avatars_data` / `media_data` hoặc proxy host đặt `client_max_body_size < 260M` |
| Cloudflared Web UI không chạy | `podman logs tyyoj-backend-prod \| grep -i cloudflared` | Không có `podman-remote` / `podman.sock` trong container backend (xem Mục 2 & Mục 4 Lựa chọn A) |

```bash
# Theo dõi log của tất cả container production cùng lúc
mkdir -p ~/logs
podman logs --follow $(podman ps --filter "name=tyyoj-" -q) 2>&1 | tee ~/logs/tyyoj-combined.log
```

---

*Tài liệu này là một phần của dự án [Toi Yêu Yuri Online Judge](https://github.com/toiyeuyuriiiiionlinejudge).*
*Phiên bản tiếng Anh: [Production Setup Guide](../PRODUCTION_SETUP.md)*
