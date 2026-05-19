# ScreenTailor Releases

Signed and notarized release artifacts for **ScreenTailor** — a macOS app for rectangle screen capture with zoom, trim, captions, and effects.

## Download

➡️  **[Latest release](https://github.com/IndieOrbit/ScreenTailorReleases/releases/latest)**

| File | Architecture |
|---|---|
| `ScreenTailor-*-arm64.dmg` | Apple Silicon (M1 / M2 / M3 / ...) |
| `ScreenTailor-*.dmg` | Intel |

All builds are Developer ID signed and Apple-notarized: double-click to install, no `xattr` workaround required.

## Notes

- This repository hosts only the binary release artifacts. The source code lives in a separate private repository.
- Installed copies of ScreenTailor check this repository for updates automatically (on every startup and every 6 hours) via
[electron-updater](https://www.electron.build/auto-update). The `latest-mac.yml` manifest attached to each release drives the update flow.
- For support, file an issue on this repository or use **Settings → About** within ScreenTailor.

---

© 2026 IndieOrbit
