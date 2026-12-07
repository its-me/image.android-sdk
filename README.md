# Android SDK container images

Android SDK container images for Flutter CI pipelines, built on the official `debian:stable-slim` image. Comes as three layered images (`tools`, `build-tools` and the platform SDK), each adding one SDK component on top of the previous one, released independently whenever Google publishes a new version.

## Images

### tools

**Dockerfile:** [`Dockerfile.tools`](Dockerfile.tools)\
**Base:** `debian:stable-slim`

Installs OpenJDK 21, the [Android CLI](https://developer.android.com/tools/agents/android-cli) (`android`, replacing the deprecated `sdkmanager`) plus `adb` and other platform tools, and the system packages typically needed for Flutter CI (Ruby, `build-essential`, `curl`, `git` and others). Includes the `android-wait-for-emulator` helper script.

The CLI is Google's standalone launcher at `/usr/local/bin/android`, owned by the `android-sdk` user, so containers can run `android update` themselves to get a newer CLI without a new image.

```
docker pull ghcr.io/its-me/android-sdk:tools
```

### build-tools

**Dockerfile:** [`Dockerfile.build-tools`](Dockerfile.build-tools)\
**Base:** the `tools` image

Adds the Android build tools (`aapt`, `d8`, `zipalign` and others) via `android sdk install`.

```
docker pull ghcr.io/its-me/android-sdk:build-tools
```

### platform

**Dockerfile:** [`Dockerfile`](Dockerfile)\
**Base:** the `build-tools` image

Adds the Android platform SDK for a specific API level via `android sdk install`.

```
docker pull ghcr.io/its-me/android-sdk:latest
```

## Usage

Use the image as a base and add Flutter on top:

```dockerfile
FROM ghcr.io/its-me/android-sdk:latest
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
    container: ghcr.io/its-me/android-sdk:37.0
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

## How it's built

- Each image has a daily check that dispatches the release workflow for every new upstream version without a tag in this repository:

  | Workflow | Schedule (UTC) | Watches |
  |----------|----------------|---------|
  | `tools: check release` | 00:00 | [Android CLI `METADATA`](https://dl.google.com/android/cli/latest/linux_x86_64/METADATA) (the file `android update` checks) |
  | `build-tools: check release` | 01:00 | [Android SDK repository XML](https://dl.google.com/android/repository/repository2-3.xml): `build-tools;<version>` |
  | `platform: check release` | 02:00 | [Android SDK repository XML](https://dl.google.com/android/repository/repository2-3.xml): `platforms;android-<version>` |

- The release workflow can also be dispatched manually with an explicit version; it builds the image, pushes it to GHCR, then copies it to Docker Hub and Quay.io
- The repository tag (`tools-<version>`, `build-tools-<version>`, or `<version>` for platform) is created once the release is published everywhere, so a failed release is retried by the next check
- A release cascades upward in the same run: releasing `tools` also rebuilds the current `build-tools` and platform versions on top of it, and releasing `build-tools` also rebuilds the current platform version. Older pinned version tags are immutable and never rebuilt
- The `tools` build runs `android update` and fails unless the installed CLI matches the requested version

## License

[MIT](LICENSE)
