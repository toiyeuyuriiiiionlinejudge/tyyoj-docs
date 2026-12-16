# tyyoj-docs

Dedicated **Prebuilt Product** Offline Technical Documentation Portal for **Toi Yêu Yuri Online Judge (`TYYOJ` / `toiyeuyuriiiiionlinejudge`)**, bundled directly at `/docs/` in the Product distribution ([**`tyyoj`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj)).

> 🔧 **Want to compile Rust & every component from source?** See the dedicated [**`tyyoj-docs-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-docs-src) documentation and [**`tyyoj-src`**](https://github.com/toiyeuyuriiiiionlinejudge/tyyoj-src) repository.

Start with the [Prebuilt Production Setup Guide](docs/PRODUCTION_SETUP.md) or [Hướng dẫn Triển khai Bản Dựng Sẵn](docs/vi/PRODUCTION_SETUP.md).

- **Portal URL**: Served locally behind Nginx at `http://localhost:7729/docs/` (or your configured `TYYOJ_HTTP_PORT`) and behind Cloudflare Tunnel / TLS at `https://your-domain.example/docs/`.
- **Zero External CDNs**: Docsify core scripts, themes, and all PrismJS language grammars are bundled locally under `docs/vendor/`.
- **Zero Rust Toolchain Required on Server**: `tyyoj-backend`, `tyyoj-judge`, and `tyyoj-ide-runner` pull prebuilt Linux `x86_64` OCI images from GHCR, while `tyyoj-frontend` and Node services (`tyyoj-realtime`, `tyyoj-media`, `tyyoj-docs`) build locally via `npm`.
