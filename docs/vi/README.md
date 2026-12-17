# Tài Liệu Kỹ Thuật Toi Yêu Yuri Online Judge (`TYYOJ`) — Bản Product

Chào mừng bạn đến với **Tài Liệu Product Dựng Sẵn (`/docs/`)** chính thức của **Toi Yêu Yuri Online Judge (`TYYOJ`)**.

> **[!TIP]** **Bạn muốn biên dịch toàn bộ từ mã nguồn Rust?** Hãy xem [**`tyyoj-docs-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src) và [**`tyyoj-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-src) để hướng dẫn build từ source và đóng gói container.

Tài liệu này hướng dẫn vận hành kho [**Product gọn nhẹ (`toiyeuyuriiiiionlinejudge/tyyoj`)**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj) theo **Kiến trúc Hybrid Dựng Sẵn**:

### Cài Đặt Một Lệnh Duy Nhất (`curl`)

```bash
curl -fsSL https://raw.githubusercontent.com/toiyeuyuriiiiionlinejudge/tyyoj-installer/main/install.sh | bash
```

---

## Điểm Nổi Bật Của Bản Product

- **Nhân Rust Dựng Sẵn Trên GHCR (Không cần cài Rust/Cargo)**: Tự động kéo image Linux `x86_64` dựng sẵn bởi GitHub Actions (`ghcr.io/toiyeuyuriiiiionlinejudge/tyyoj-backend`, `tyyoj-judge`, `tyyoj-ide-runner`). **Máy chủ đích KHÔNG cần cài Rust, `cargo` hay `rustc`.**
- **Build `npm` & Giao Diện Cục Bộ**: Chỉ tải qua **HTTPS** các kho mã nguồn nhẹ (`tyyoj-frontend`, `tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`) và biên dịch React 19 Vite + dịch vụ Node.js ngay trên máy chủ đích.
- **Podman Rootless, Nâng Cấp An Toàn & Sao Lưu Tối Thiểu Quyền**: Vận hành 10 container gia cố bảo mật (gồm `tyyoj-backup-prod` chỉ đọc volume, không gắn `podman.sock`, chạy hằng ngày lúc `03:00 UTC+7`, lưu `7` ngày), hỗ trợ tùy biến thương hiệu 2 dòng trên Navbar và nâng cấp 1 lệnh `./update.sh` (ghép biến `.env.production` không ghi đè, sao lưu trước migrate, kiểm tra health và tự dọn image dư).
- **100% Offline, Không CDN Ngoài**: Toàn bộ font, KaTeX / MathJax SVG nạp lười, CodeMirror 6 và tài liệu Docsify đóng gói nội bộ hoàn toàn.

---

## Điều Hướng Nhanh

- [Hướng Dẫn Triển Khai Product Dựng Sẵn](PRODUCTION_SETUP.md)
- [Tham Chiếu `.env.production`, Thương Hiệu & SEO](site/env-branding-seo.md)
- [Tự Khởi Động Hệ Thống & Phục Hồi Sau Reboot](operations/auto-startup.md)
- [Điều Phối Podman & Tùy Biến Cổng](site/deployment.md)
- [Kiến Trúc Hệ Thống & Định Danh `{type}id`](site/architecture.md)
- [Đường Hầm Cloudflared (Web UI)](site/cloudflared.md)

---

## Nguồn Gốc & Tri Ân

TYYOJ kế thừa và phát triển từ di sản của **VNOI Online Judge** và hệ sinh thái mã nguồn mở **DMOJ**. Xem chi tiết tại [Đóng góp & Ghi nhận](about/CREDITS.md).
