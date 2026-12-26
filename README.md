# Nacho-RDNA1

Source code for **nacho**, the low-tier RDNA 1 build for AMD Radeon RX 5000 series and related
RDNA 1 Radeon Pro cards.

- **Engine:** LumeGX 1.0.8 source fork (Rust) - stable v1.0.11, commit `9a411b6`
- **Launcher:** Play Nacho Launcher v3 source (C# WinForms) - `launcher/`
- Source code only: no game files, no compiled binaries, no saves.

Current version: **v1.0.11** (stable; tested on RDNA 1 hardware: RX 5600 XT 6 GB).

## Repository layout

| Path | What it is |
| --- | --- |
| `apps/larp/`, `crates/` | Engine workspace source |
| `shaders/`, `locales/`, `docs/`, `tools/` | Shader sources, locales, docs, tools |
| `launcher/` | Play Nacho Launcher v3 source: `NachoLauncher.cs`, `MakeIcon.cs`, `build.ps1`, `app.manifest`, `assets/`, `test/` (see `launcher/README.md`) |
| `README.md`, `SOURCE.md`, `CHANGELOG.md`, `LICENSE` | This guide, provenance and change list, upstream changelog, GPL-3.0 license |

## What changed vs LumeGX 1.0.8 (upstream `d9b9e5e`)

- `f760c72` - F5 parallel DXC build pool + F1 AMD unasked graphics-pipeline skip and fill lane
  (faster warm loads, fewer first-use pipeline hitches).
- `1954383` - view-slack: typed buffer views get 4 KiB slack inside their host copies.
- `ae7bd77` - regression test for exact-fill zlib streams.
- `9a411b6` - Series S implicit swap chain capped at 1920x1080; ambient fill scaled by the
  exposure ceiling; traced screen-probe bounce light OFF by default with gain clamp.

Full details, upstream attribution and commit descriptions: [SOURCE.md](SOURCE.md).

## Build

Requirements: Windows 10/11 x64, Rust 1.98.1 (pinned by `rust-toolchain.toml`), Visual Studio
2022 C++ Build Tools, and Windows 10/11 SDK (`dxc.exe`).

```powershell
# Engine -> target\release\larp.exe (shipped in the package as bin\larp.exe)
cargo build --release --locked

# Optional native Zen 3 build (Zen 3 or newer CPU only):
$env:RUSTFLAGS = "-C target-cpu=znver3"; cargo build --release --locked
```

```powershell
# Launcher -> launcher\dist\Play Nacho Launcher.exe
powershell -NoProfile -ExecutionPolicy Bypass -File launcher\build.ps1

# Launcher launch contract test:
powershell -NoProfile -ExecutionPolicy Bypass -File launcher\test\contract-test.ps1
```

Stable v1.0.11 binaries built from this source:

- Engine `bin\larp.exe`: 16,675,840 bytes, SHA-256
  `3B041EF299A7A176433E0720A8E72A04295993E6219DDCF0CE079CFCE985C74C`
- Launcher `Play Nacho Launcher.exe`: 96,768 bytes, SHA-256
  `C2168C92426FE1EA2173DD86A8941D98A0CC57EB47531895ACF2F2141EF57176`

## Where the compiled build is published

- Compiled stable build (package zip, no saves): Releases of this repository -
  [nacho-v1.0.11](https://github.com/halfbak3dnacho/Nacho-RDNA1/releases/tag/nacho-v1.0.11)
- Public test builds: [halfbak3dnacho/nacho-test-build](https://github.com/halfbak3dnacho/nacho-test-build)
  (latest `nacho-test-2026-12-22-r2`, engine `54d687f`)
- High-tier build source: [halfbak3dnacho/nacho-cheese](https://github.com/halfbak3dnacho/nacho-cheese)

## License

GPL-3.0-or-later. See [LICENSE](LICENSE) and [SOURCE.md](SOURCE.md). Upstream engine: LumeGX-RDNA1
(LumeGX 1.0.8) by gabztoo and contributors, pulled and modified/adapted in this build (including
SonicRaT's PR #45 replacement-shader work, commit `4cd580f`; not an exact merge of upstream).
LumeGX is itself a modified version of larp-amd / larp / VIctory by Marvisak and contributors
(https://github.com/Marvisak/VIctory, GPL-3.0-or-later). No game files are included; not
affiliated with Rockstar Games or Take-Two Interactive.
