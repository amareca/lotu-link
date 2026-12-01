# LOTU Link

**Español** | [English](README.en.md)

[![Release](https://img.shields.io/badge/release-v0.1.0-8dc63f?style=flat-square)](https://github.com/amareca/lotu-link/releases/tag/v0.1.0)
[![Plataforma](https://img.shields.io/badge/plataforma-Windows%2010%2F11-0078D6?style=flat-square&logo=windows11&logoColor=white)](#requisitos)
[![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app)
[![Svelte](https://img.shields.io/badge/Svelte-5-FF3E00?style=flat-square&logo=svelte&logoColor=white)](https://svelte.dev)
[![Licencia](https://img.shields.io/badge/licencia-MIT-blue?style=flat-square)](LICENSE)

Aplicación de escritorio para ver y controlar un Android por USB, con captura PNG y
grabación MP4. Windows es el primer objetivo; la arquitectura está preparada para
macOS y Linux.

<p align="center">
  <img src="assets/lotu-link-main.png" alt="LOTU Link sin sesión activa" width="420">
</p>

## Requisitos

- Node.js y pnpm.
- Rust (toolchain stable de Tauri 2).
- WebView2 (incluida en Windows 11 y en las instalaciones recientes de Windows 10).
- ADB accesible en el `PATH` durante el desarrollo. El JAR de scrcpy está incluido
  en `src-tauri/resources/`.

## Desarrollo

```powershell
pnpm install
pnpm tauri dev
```

## Comprobaciones

```powershell
pnpm check
pnpm test
pnpm build
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Build de producción

```powershell
pnpm tauri build
```
