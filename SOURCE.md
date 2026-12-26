# Source, provenance and license

nacho low-tier build is a GPL-3.0-or-later fork of the **LumeGX 1.0.8** engine for AMD RDNA 1
cards (Radeon RX 5000 series and related RDNA 1 Radeon Pro cards). This repository is the complete
corresponding source of the stable **v1.0.11** build's engine (`bin\larp.exe`) and of
**Play Nacho Launcher v3** (`Play Nacho Launcher.exe`). It contains source code only: no game
files, no compiled binaries, no saves.

## Upstream projects and attribution

- Engine: **LumeGX-RDNA1** (LumeGX 1.0.8) by gabztoo and contributors,
  https://github.com/gabztoo/LumeGX-RDNA1, commit
  `d9b9e5e787613f529fd77745aad0505a9972d2c5` ("release: version 1.0.8", tag `v1.0.8`),
  GPL-3.0-or-later. This build pulls and modifies/adapts LumeGX 1.0.8 (with the commits listed
  below), including SonicRaT's replacement-shader work (LumeGX-RDNA1 PR #45, commit `4cd580f`);
  it is not an exact merge of the upstream tree. LumeGX is itself a modified version of
  larp-amd / larp / VIctory by Marvisak and contributors
  (https://github.com/Marvisak/VIctory, GPL-3.0-or-later); the upstream `LICENSE` and
  `CHANGELOG.md` are kept in this repository.
- Optional upstream launcher: `LumeGX Launcher.exe` (LumeGX Vista by dgm21,
  https://github.com/dgm21/LumeGX-Vista, GPL-3.0-or-later); its source is in
  `apps/larp-launcher/` as upstream ships it (bundled unchanged in the release packages, not
  built here).
- Custom launcher: `Play Nacho Launcher.exe` (launcher v3), source in `launcher/`,
  GPL-3.0-or-later.
- No game files, game code or copyrighted game assets are included in this repository. Not
  affiliated with Rockstar Games or Take-Two Interactive.

## Changes on top of LumeGX 1.0.8 (`d9b9e5e`) for stable v1.0.11

| Commit / part | What it does |
| --- | --- |
| `f760c72` | F5 parallel DXC build pool (identical DXIL output) + F1 AMD unasked graphics-pipeline skip (#3349) and fill lane (#5242) - faster warm loads, fewer first-use pipeline hitches. |
| `1954383` | Typed buffer SRV/UAV views get 4 KiB slack inside their host copies (windowed views unchanged; no shader or cache-key change). |
| `ae7bd77` | Regression coverage for exact-fill zlib streams (no engine code change; the code already handles exact-fill streams). |
| `9a411b6` | Series S implicit swap chain capped at 1920x1080; ambient fill (and its sky share) scaled by the exposure ceiling; traced screen-probe bounce light OFF by default with gain clamp (`LARP_SCREEN_PROBES_TRACE=1` re-enables; `LARP_SCREEN_PROBES_GAIN=0..8`). |
| `launcher/` | Play Nacho Launcher v3 source (v3.0.0.0): RDNA 1 / Series S defaults, GPU/TIER row, Options overlay, themes, launch contract test. |

Later public test builds (engine `417f963` / `54d687f`: white-out exposure guard and room-mark
sky cut) are documented and sourced in `halfbak3dnacho/nacho-test-build` releases; they are not
part of this stable source snapshot.

## Build

Toolchain selected by `rust-toolchain.toml`: rustc 1.98.1 (48a229cea 2026-09-01), cargo 1.98.1
(797e8a9bc 2026-08-05), x86_64-pc-windows-msvc.

Engine, from the repository root:

```powershell
cargo build --release --locked
```

writes `target\release\larp.exe` (shipped in the package as `bin\larp.exe`). Stable v1.0.11
binary: 16,675,840 bytes, SHA-256
`3B041EF299A7A176433E0720A8E72A04295993E6219DDCF0CE079CFCE985C74C`. The engine binary is not
bit-reproducible across builds. Optional native Zen 3 build:
`RUSTFLAGS="-C target-cpu=znver3" cargo build --release --locked` (Zen 3 or newer CPU only).

Launcher:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File launcher\build.ps1
```

builds `launcher\dist\Play Nacho Launcher.exe` (96,768 bytes, SHA-256
`C2168C92426FE1EA2173DD86A8941D98A0CC57EB47531895ACF2F2141EF57176`) with .NET Framework 4.x
`csc.exe` 14.8.10001.0. The launch contract test is `launcher\test\contract-test.ps1`.

## Where compiled builds are published

- Compiled stable build (package zip, no saves): Releases of this repository -
  https://github.com/halfbak3dnacho/Nacho-RDNA1/releases/tag/nacho-v1.0.11 (tested on RX 5600 XT 6 GB).
  The source corresponding to that release is this repository at tag `nacho-v1.0.11`.
- Public test builds: https://github.com/halfbak3dnacho/nacho-test-build (latest
  `nacho-test-2026-12-22-r2`, engine `54d687f`).
- High-tier sibling source/build repository: https://github.com/halfbak3dnacho/nacho-cheese.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). Upstream LumeGX license and copyright notices are
retained in `LICENSE` and the upstream source files.
