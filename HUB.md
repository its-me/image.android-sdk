<!-- Android SDK container images for Flutter CI: tools, build-tools and platform layers -->

# Android SDK container images

Android SDK container images for Flutter CI pipelines, built on the official `debian:stable-slim` image. Comes as three layered images (`tools`, `build-tools` and the platform SDK), each adding one SDK component on top of the previous one, released independently whenever Google publishes a new version.

Source: [github.com/its-me/image.android-sdk](https://github.com/its-me/image.android-sdk)

## Images

### tools

**Base:** `debian:stable-slim`

Installs OpenJDK 21, the [Android CLI](https://developer.android.com/tools/agents/android-cli) (`android`, replacing the deprecated `sdkmanager`) plus `adb` and other platform tools, and the system packages typically needed for Flutter CI (Ruby, `build-essential`, `curl`, `git` and others). Includes the `android-wait-for-emulator` helper script.

The CLI is Google's standalone launcher at `/usr/local/bin/android`, owned by the `android-sdk` user, so containers can run `android update` themselves to get a newer CLI without a new image.

```
docker pull 1tsme/android-sdk:tools
```

### build-tools

**Base:** the `tools` image

Adds the Android build tools (`aapt`, `d8`, `zipalign` and others) via `android sdk install`.

```
docker pull 1tsme/android-sdk:build-tools
```

### platform

**Base:** the `build-tools` image

Adds the Android platform SDK for a specific API level via `android sdk install`.

```
docker pull 1tsme/android-sdk:latest
```

## Usage

Use the image as a base and add Flutter on top:

```dockerfile
FROM 1tsme/android-sdk:latest
RUN wget -qO /tmp/flutter.tar.xz https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_<version>-stable.tar.xz \
    && tar xf /tmp/flutter.tar.xz -C /opt \
    && rm /tmp/flutter.tar.xz
ENV PATH="/opt/flutter/bin:$PATH"
```

Or run a GitHub Actions job in it, pinned to a platform version for reproducible builds:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    container: 1tsme/android-sdk:37.0
```

## Tags

Platform versions follow the upstream scheme: plain integers or decimals (`35`, `36.1`, `37.0`) for standard releases, and `<version>-ext<n>` for extension releases.

| Tag | Description |
|-----|-------------|
| `latest` | Latest platform SDK release |
| `<version>` | Specific platform SDK version (e.g. `37.0`) |
| `<major version>` | Latest platform SDK of a major release (e.g. `37`) |
| `<version>-ext<n>` | Platform SDK extension release (e.g. `35-ext14`) |
| `build-tools` | Latest build-tools release |
| `build-tools-<version>` | Specific build-tools version (e.g. `build-tools-37.0.0`) |
| `build-tools-<version>-rc<n>` | Build-tools release candidate (e.g. `build-tools-37.0.0-rc1`) |
| `build-tools-<major version>` | Latest build-tools of a major release (e.g. `build-tools-37`) |
| `tools` | Latest Android CLI release |
| `tools-<version>` | Specific Android CLI version (e.g. `tools-1.1.17123800`) |

## Platforms

`linux/amd64`

## Registries

| Registry | Image |
|----------|-------|
| GitHub Container Registry | [`ghcr.io/its-me/android-sdk`](https://ghcr.io/its-me/android-sdk) |
| Docker Hub | [`1tsme/android-sdk`](https://hub.docker.com/r/1tsme/android-sdk) |
| Quay.io | [`quay.io/itsme/android-sdk`](https://quay.io/repository/itsme/android-sdk) |

## License

[MIT](https://github.com/its-me/image.android-sdk/blob/main/LICENSE)
