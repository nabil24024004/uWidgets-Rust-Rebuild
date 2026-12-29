# uWidgets (Rust Edition) — v1.0.1 Release Notes

> **Patch Release (`v1.0.1`)** — Fixes a crash when minimizing the Settings window, hardens minimize/resize handling across all native windows and the Liquid Glass renderer, and updates the version metadata and MSIX packages.

---

## Downloads

| Artifact | Size | Description | SHA-256 |
| :--- | :---: | :--- | :--- |
| **`uWidgets-Rust-v1.0.1-Portable.exe`** | **3.50 MB** | Standalone single-file portable executable — drop anywhere and run | `648e93857a1cfcf991672496d51267d22aadf43180ef16558713f6a09628f9f5` |
| **`uWidgets-Rust-v1.0.1-x64-Store.msix`** | **1.98 MB** | Microsoft Store Partner Center upload package (`NeoSparkX.uWidgets`, Store ID `9NDGKTPBF48G`) | `59df73247baaa09d6b2c1ff6f8c3d5ae95c329191bd186e3d415b2a3ee2383c7` |
| **`uWidgets-Rust-v1.0.1-x64-Sideload.msix`** | **1.98 MB** | Signed MSIX package for local Windows 10/11 sideloading (pair with `uWidgets-TestCert.cer`) | `1124eaf9ff6de85fdc3d553c4ea3cc26b4cb786496e594e10571c7162e31d69c` |

---

## What's Fixed in v1.0.1

### Bug Fixes & Stability
- **Fixed crash when minimizing the app**: When minimizing the Settings window, Windows sent `WM_SIZE` with `SIZE_MINIMIZED` and a `0×0` client rect, which previously caused the scrollbar thumb calculation to call `.clamp(32.0, 24.0)` and abort. Extracted `compute_scrollbar_thumb(...)` to skip drawing on tiny/minimized heights (`<= 24` DIPs) and safely bound `min_thumb` to `track_h`.
- **Safe minimize & zero-size handling across all windows**: Ignored `SIZE_MINIMIZED` and zero-sized client rects in `WM_SIZE` (preserving DirectComposition swapchains and scroll state) and skipped rendering in `WM_PAINT` when `IsIconic(hwnd)` is true in `settings_window.rs`, `widget_window.rs`, `edit_window.rs`, and `update_popup.rs`.
- **Hardened Liquid Glass tiny-surface math**: Guarded dynamic `.clamp(...)` bounds in `synthesize_liquid_glass_pbgra` so very small surfaces cannot panic.
- **Regression tests**: Added unit tests covering scrollbar thumb computation on minimized/tiny heights and Liquid Glass rendering on tiny surfaces (`12 passed, 0 failed`).

### Packaging & Build
- Updated version numbers from `1.0.0` to `1.0.1` across app, setup, and MSIX manifests (`AppxManifest.xml` set to `1.0.1.0`).
- Updated `scripts/build-msix.ps1` to detect `CARGO_TARGET_DIR` and update the package `Version` attribute cleanly.

---

## Installation & Upgrade

1. **Microsoft Store:** Install or update directly from **[Microsoft Store (`9NDGKTPBF48G`)](https://apps.microsoft.com/detail/9NDGKTPBF48G)** for automatic silent Store updates.
2. **Portable:** Run **`uWidgets-Rust-v1.0.1-Portable.exe`** (`3.50 MB`) from any folder.
3. **Sideload MSIX:** Install **`uWidgets-Rust-v1.0.1-x64-Sideload.msix`** (`1.98 MB`) after trusting `uWidgets-TestCert.cer`.

---

## Previous Release — v1.0.0 Highlights

- **Dual-Channel Automatic Updater (`Settings → About`)**: Microsoft Store (`StoreContext`) + GitHub Releases / NeosparkX checks with SHA-256 verification and MSIX-safe `%LOCALAPPDATA%\uWidgets` storage.
- **Real-Time SDF Liquid Glass Optical Engine (`Settings → Appearance`)**: 4 presets (Crystal, iOS 26, Deep Frost, Prism), 8 live sliders, 9 glass dye tints, and always-on Windows 11 Acrylic mode.
- **4 Redesigned Liquid Glass Clock Faces**: Analog I, Analog II, Analog III, and Flip Clock.
- **Dedicated Weather Tab & Instant Startup (`Settings → Weather`)**: Disk-cached `weatherCache.json`, IP auto-detect, city search, unit toggles, and configurable refresh intervals.
- **Native Windows Setup Installer & Multi-Res App Icon**: Per-user install without UAC and embedded Liquid Glass icons across Windows shell surfaces.
