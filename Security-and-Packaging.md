# Security & Packaging Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/security-architecture.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/security-architecture-light.svg">
  <img src="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/security-architecture.svg" alt="Corevia Client Security & Packaging Architecture" width="100%"/>
</picture>

## Dev vs. Release Build Modes

| Aspect | Dev (`cargo run` / `cargo test`) | Release / Dist (`cargo dist`) |
| --- | --- | --- |
| **Binary layout** | Single self-contained executable | `corevia` + external `i18n.{dll,so,dylib}` |
| **Localization** | Embedded via `embedded-i18n` feature | Compiled by `build.rs` via `rustc` directly |
| **Console window** | Open with live ANSI-colored logs (`DEBUG`) | Hidden (`windows_subsystem = "windows"`) |
| **Debug sidecars** | Standard debug symbols | Stripped (`/DEBUG:NONE`, no `.pdb`/`.lib`/`.exp`) |

## External `i18n` SHA-256 Integrity Gate (DLL Hijacking Protection)

1. During release compilation, `crates/gui/build.rs` invokes `rustc` directly (avoiding recursive Cargo workspace deadlocks) to build `crates/i18n/src/lib.rs` as a stripped `cdylib` (`-C opt-level=3 -C debuginfo=0 -C panic=abort -C strip=symbols`).
2. `build.rs` computes the **SHA-256** digest of the freshly compiled `i18n.{dll,so,dylib}` and embeds it into `corevia` via `COREVIA_I18N_SHA256`.
3. At startup, `crates/core/src/i18n.rs` hashes the on-disk library and compares it in **constant time (`ct_eq`)** **before** calling `LoadLibraryW` / `dlopen`.
4. If the library is missing or modified by even 1 byte, loading is refused, the error is logged, and the splash screen halts safely with `"Missing required libraries"` and an `Exit` button (never exposing internal filenames in the UI).

## OS-Native Encrypted "Remember Me"

Plaintext passwords are **never** stored in `settings.json` or portable `.dat` files. Each platform binds saved credentials to the local machine and user account:

- **Windows**: Native **DPAPI** (`CryptProtectData` / `CryptUnprotectData`) with host + user entropy, plus explicit zero-overwrite on `clear()`.
- **macOS**: Native **System Keychain** (`/usr/bin/security`).
- **Linux**: Native **Secret Service** (`secret-tool`), with an authenticated fallback (`16-byte nonce + SHA-256-CTR + HMAC-SHA256`, file mode `0600`) cryptographically bound to `/etc/machine-id`.
