# Localization & Themes

## Dynamic 3-Language Localization (`crates/i18n`)

- **Sole source of truth**: Every user-facing string in Corevia Client lives in `crates/i18n/src/lib.rs` (zero external dependencies, 1,300+ verified keys).
- **Supported languages**:
  - **English (`en`)** — default
  - **Russian (`ru`)**
  - **Belarusian (`be`)**
- **Instant switching**: Changing language in Settings updates the entire UI immediately without restarting and persists to `settings.json`.
- **Key convention**: Dot-notation (`domain.slug`, e.g., `"leads.create_lead"`, `"quotes.status.draft"`) mapping to `(en, ru, be)`. Dynamic templates use `{0}`, `{1}`, ... via `i18n::tf(...)`.

## Dual Themes & Typography

Corevia Client uses **Merriweather** (`Merriweather 24pt` for UI & `Merriweather 36pt` for display headers) and ships with two handcrafted color palettes defined in `crates/gui/src/theme.rs`:

| Theme | Palette |
| --- | --- |
| **Dark** | **Nordic Obsidian & Emerald Teal** (`#0b1016` canvas, `#131c26` cards, `#22b8a6` / `#38d2be` primary accent) |
| **Light** | **Alabaster Mint & Deep Pine Teal** (`#e6edf2` canvas, `#ffffff` cards, `#0d9488` / `#0f766e` primary accent) |
| **System** | Automatically syncs with Windows Registry, macOS `AppleInterfaceStyle`, or Linux XDG Portal / GNOME / KDE |

## Native OS Integration

- **Windows (`x64`, `arm64`)**: `DX12`, DWM dark/light title bar, `Shell_NotifyIconW`, `winmm` audio, embedded Win32 PerMonitorV2 manifest.
- **macOS (`x64`, `arm64`)**: `Metal`, native traffic lights, `osascript` notifications, `afplay` audio, `.pkg` installer.
- **Linux (`x64`, `arm64`)**: `Vulkan`/`GL` (`X11` + `Wayland`), `notify-send`, `paplay`/`pw-play`/`ffplay`, `.deb` & `.tar.gz` packages.
