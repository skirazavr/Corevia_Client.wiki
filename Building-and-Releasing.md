# Building & Releasing

## Workspace Crates

| Crate | Role |
| --- | --- |
| `crates/i18n` | Zero-dependency `cdylib` + `rlib` localization table (**EN / RU / BE**) |
| `crates/core` | Domain models, OS-native encrypted credential storage, structured logging, SHA-256 `i18n` loader |
| `crates/api` | `reqwest` + `rustls` HTTP/GraphQL client, multipart uploads, CSRF handling, AI SSE streaming, STOMP WebSocket |
| `crates/gui` | Iced `0.14` (`wgpu`) UI, Nordic/Alabaster themes, custom title bar, Markdown renderer, `build.rs` |
| `xtask` | Build & release automation (`cargo dist`, `cargo xtask check`, `bump`, `doctor`, `changelog`, `clean-logs`) |

## Prerequisites

- **Rust** stable toolchain (2024 edition via [rustup](https://rustup.rs/))
- **Linux (Ubuntu / Debian)** system libraries:
  ```bash
  sudo apt-get update && sudo apt-get install -y \
    pkg-config libgtk-3-dev libxkbcommon-dev libwayland-dev \
    libx11-dev libxcursor-dev libxi-dev libxrandr-dev libfontconfig1-dev
  ```

## Mandatory Verification Commands

Every change must pass all three checks with **0 warnings**:

```bash
cargo clippy --workspace --all-targets -- -D warnings
cargo clippy -p corevia-gui --bin corevia --no-default-features -- -D warnings
cargo test --workspace
```

## Clean Local Release Build (`cargo dist`)

`.cargo/config.toml` redirects build intermediates into `target/intermediates` and registers `cargo dist`:

```bash
cargo dist
```

This produces a clean `dist/` folder containing only `corevia` + `i18n.{dll,so,dylib}` with fat LTO and stripped symbols.

## Automated 6-Platform Release Bot

GitHub Actions workflow `.github/workflows/rust.yml` monitors `version` in root `Cargo.toml`:
- Normal commits without a version bump skip the release matrix.
- Bumping `version` in `Cargo.toml` (or pushing a `v*` tag) triggers builds for all 6 targets (`Windows / macOS / Linux` × `x64 / arm64`) with `--no-default-features`, generates `CHANGELOG.md` and `SHA256SUMS.txt`, and publishes a **GitHub Release**.
