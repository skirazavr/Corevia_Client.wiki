# Installation & Configuration

## Pre-Built Releases

Download the latest archive or installer for your OS from **[Releases](https://github.com/skirazavr/Corevia_Client/releases)** (each release includes `SHA256SUMS.txt`):

| OS | Architectures | Package | Installation |
| --- | --- | --- | --- |
| **Windows** | `x64`, `arm64` | `corevia-windows-*.zip` | Extract `corevia.exe` + `i18n.dll` into a folder and run `corevia.exe` |
| **macOS** | `x64`, `arm64` | `corevia-macos-*.pkg` / `.tar.gz` | Install `Corevia.app` (bundles `libi18n.dylib`) into `/Applications` |
| **Linux (Debian/Ubuntu)** | `x64`, `arm64` | `corevia-linux-*.deb` | `sudo apt install ./corevia-linux-*.deb` |
| **Linux (Portable)** | `x64`, `arm64` | `corevia-linux-*.tar.gz` | Extract `corevia` + `libi18n.so` and run `./corevia` |

> **Important**: In release builds, `corevia` and `i18n.{dll,so,dylib}` must stay together in the same directory. The client verifies the SHA-256 digest of `i18n` before loading it.

## `settings.json`

On first launch, Corevia Client creates a human-readable `settings.json` next to the executable (or falls back to the OS user config directory if the executable directory is read-only):

- **Windows**: `%APPDATA%\Corevia\settings.json`
- **macOS**: `~/Library/Application Support/Corevia/settings.json`
- **Linux**: `~/.config/corevia/settings.json`

```json
{
  "theme": "system",
  "serverUrl": "http://localhost:8080",
  "soundEnabled": true,
  "language": "en"
}
```

| Field | Values | Default |
| --- | --- | --- |
| `theme` | `"system"`, `"dark"`, `"light"` | `"system"` |
| `serverUrl` | Base URL of your Corevia Server | `"http://localhost:8080"` |
| `soundEnabled` | `true` / `false` | `true` |
| `language` | `"en"`, `"ru"`, `"be"` | `"en"` |

## Environment Variables

| Variable | Purpose |
| --- | --- |
| `COREVIA_API_URL` | Overrides `serverUrl` from `settings.json` (highest priority). |
| `COREVIA_LOG` | Controls log verbosity: `trace`, `debug`, `info`, `warn`, `error`, or `off`. Defaults to `debug` in dev builds and `info` in release builds. |

## Logs & Crash Reports

- Rotating log file: `corevia.log` (5 MB max per file, keeps 5 rotated backups).
- Crash reports: automatically pruned to keep the most recent 10 files.
- Plaintext passwords, cookies, CSRF tokens, and API secrets are never written to logs.
