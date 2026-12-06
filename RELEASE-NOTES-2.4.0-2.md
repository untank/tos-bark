# Bark 2.4.0-2 for TOS 7

TOS 7 Docker application package (four files) for [Bark](https://github.com/Finb/bark-server).

Documentation revision: expanded the app-center descriptions with the iOS
client, APNs delivery and notification features, rewrote the important notes,
and updated the publisher to `Lesmor`. The upstream image and features are
unchanged.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `bark_x86_64.tar.gz` | `bb71f02018d53568ef5757e0d7da0a8c2d5fbd1a1d8edfa19cae466094bb2508` |
| aarch64 | `bark_aarch64.tar.gz` | `eaf26b97d57a4414bf2223f356354dac6127d0ed09a839ba1fa4f6533439880f` |

## Details

- Upstream image: `finab/bark-server:v2.4.0` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `bark`; `depend`: `["DockerEngine"]`
- Web/API: host `18084` → container `8080`
- Container user: `1000:1000` (non-root)
- Data: `/Volume1/DockerAppData/bark/data` → `/data`
- No web admin UI: install the Bark iOS app, point it at this server and copy
  the device key. There is no default administrator password.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy,
  `/ping` HTTP 200, process running as UID 1000, and the data directory was
  mounted.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream Bark is licensed under **MIT**. Source:
<https://github.com/Finb/bark-server>. This package distributes only the TOS
integration files and does not modify the upstream application.
