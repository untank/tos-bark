# Bark for TOS 7 · Docker application

TOS 7 Docker application package for Bark (package version `2.4.0-1`).
App Center installs it through DockerEngine and runs the upstream `finab/bark-server:v2.4.0` image.

## Package

```text
bark_<arch>.tar.gz
├── config.ini
├── bark.lang
├── bark.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `bark`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18084`, protocol `http`
- Web: host `18084` → container `8080`
- Data: /Volume1/DockerAppData/bark/data:/data
- Container user: `1000:1000`

## Requirements

- TOS 7.1, x86_64 (`amd64`) or aarch64 (`arm64`)
- DockerEngine installed and enabled in App Center
- Host port `18084` free

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Notes

- MIT
-  在 Web UI/客户端配置设备 key；无默认管理员密码。
- Upstream: https://github.com/Finb/bark-server

## License

MIT. Upstream: https://github.com/Finb/bark-server
