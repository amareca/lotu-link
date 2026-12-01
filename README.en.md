# LOTU Link

[Español](README.md) | **English**

[![Release](https://img.shields.io/badge/release-v0.1.0-8dc63f?style=flat-square)](https://github.com/amareca/lotu-link/releases/tag/v0.1.0)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6?style=flat-square&logo=windows11&logoColor=white)](#requirements)
[![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app)
[![Svelte](https://img.shields.io/badge/Svelte-5-FF3E00?style=flat-square&logo=svelte&logoColor=white)](https://svelte.dev)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

Desktop app to mirror and control an Android device over USB, with native PNG capture
and MP4 recording. Windows is the first target; the architecture is ready for macOS and
Linux.

<p align="center">
  <img src="assets/lotu-link-main.png" alt="LOTU Link with no active session" width="420">
</p>

## Requirements

- Node.js and pnpm.
- Rust (Tauri 2 stable toolchain).
- WebView2 (bundled with Windows 11 and recent Windows 10 installations).
- ADB available in `PATH` during development. The scrcpy JAR is bundled in
  `src-tauri/resources/`.

## Development

```powershell
pnpm install
pnpm tauri dev
```

## Checks

```powershell
pnpm check
pnpm test
pnpm build
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Production build

```powershell
pnpm tauri build
```
