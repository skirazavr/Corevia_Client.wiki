<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/banner.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/banner-light.svg">
  <img src="https://raw.githubusercontent.com/skirazavr/Corevia_Client/main/docs/banner.svg" alt="Corevia Client Banner" width="100%"/>
</picture>

</div>

Welcome to the **Corevia Client** documentation!

**Corevia Client** is a fast, native, GPU-accelerated cross-platform desktop client for **Corevia CRM/ERP**, built in **Rust 2024** with **Iced 0.14 (`wgpu`)** — zero Electron, zero browser runtime overhead, and OS-native security.

## Documentation Map

| Page | Description |
| --- | --- |
| **[Installation & Configuration](Installation-and-Configuration)** | Platform packages (Windows / macOS / Linux), `settings.json`, `COREVIA_API_URL`, and `COREVIA_LOG`. |
| **[Features Guide](Features-Guide)** | Leads, Quotes, Deals, Bulk Import, AI Assistant & Oversight, Encrypted Chats, Webhooks, and `Ctrl+K`. |
| **[Security & Packaging](Security-and-Packaging)** | Dev vs. Release builds, external `i18n.{dll,so,dylib}` with SHA-256 verification, and OS-native Remember Me vaults. |
| **[Localization & Themes](Localization-and-Themes)** | `crates/i18n` (EN / RU / BE), Nordic Obsidian Dark & Alabaster Mint Light themes, and Merriweather typography. |
| **[Building & Releasing](Building-and-Releasing)** | Workspace crates, Clippy/Test checks, `cargo dist`, and the automated 6-platform Release Bot. |
