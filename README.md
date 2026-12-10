<div align="center">
  <img src="zuchito-avatar.png" alt="Zuchito Optimizer" width="96" />

  <h1>Zuchito Optimizer</h1>

  <p><strong>Console-style game library, performance booster, and clip studio for Windows.</strong></p>

  <p>
    <img alt="Version" src="https://img.shields.io/badge/version-1.7.0-8b5cf6?style=flat-square" />
    <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6?style=flat-square" />
    <img alt="Tauri" src="https://img.shields.io/badge/Tauri-v2-24C8DB?style=flat-square" />
    <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square" />
  </p>
</div>

---

Zuchito Optimizer brings every game into one dark, glassy home: Steam, Epic, Riot, Battle.net, Ubisoft, EA, GOG, Xbox, and any `.exe` you point it at. It also tunes Windows while you play and keeps a replay buffer ready.

## Screenshots

### Home

![Home](docs/screenshots/home.png)

### Library

![Library](docs/screenshots/library.png)

### Performance

![Performance](docs/screenshots/performance.png)

### Themes and glass

![Themes and glass](docs/screenshots/themes.png)

### First-run setup

![First-run setup](docs/screenshots/setup.png)

### Khmer interface

![Khmer interface](docs/screenshots/khmer.png)

## Features

### One library for every game
- Detects installed games from **Steam**, **Epic Games**, **Riot Games**, **Battle.net**, **Ubisoft Connect**, **EA App**, **GOG Galaxy**, and **Xbox / Microsoft Store**.
- **Universal deep scan** walks every fixed drive, including manual and portable installs on other drives. Nothing is added until you review and confirm the candidates.
- Fast rescans after the first pass. Known launchers, Unreal `-Shipping.exe` binaries, Unity `_Data` folders, and large game executables are recognized automatically.
- Add any game manually with a custom `.exe`, name, cover, and hero image.

### Console dashboard
- Full-width **Continue playing** banner with your most recent game.
- **Recent**, **Favorites**, and **Installed** rows.
- Cover-grid library with search, source filters, sorting, and grid/list views.
- Persistent left rail with avatar, quick navigation, and one-click deep scan.

### First-run setup
- Fresh installs get a three-step wizard: language, theme and glass with live preview, then library scan.
- Shows detected games, rescans launchers, and opens the existing deep-scan review for manual and portable installs.
- Skippable at any step. Existing installs skip it automatically.

### Zuchito HyperBoost
- Real-time CPU governor, **Windows 11 EcoQoS** background containment, and **P-Cores / CCD0 CPU Sets** affinity.
- High-resolution timer, **High Performance** power plan, **DirectFlip**, discrete GPU preference, and Smart RAM Guard.
- Presets: **Balanced**, **Competitive**, and **Extreme**, plus per-game profiles.
- One-click **Windows tweaks** for Game Mode, Game DVR, HAGS, DirectFlip, and raw mouse input, with visible applied/skipped feedback.
- GPU shader and temp cache cleaner.

### Replay and capture studio
- Hardware-accelerated replay buffer through **DDA + NVENC / QSV / AMF** (`H.264`, `HEVC`, `AV1`).
- Auto-clip triggers for Steam achievements, CS2 and Dota 2 GSI, League of Legends Live Client API, and Windows OCR.
- Game audio plus denoised microphone, timeline bookmarks, trimming, and one-click Discord webhook sharing.

### Themes and glass
- Eight full-app themes: **Violet**, **Ocean**, **Sage**, **Amber**, **Rose**, **Crimson**, **Glacier**, and **Mono**. Each theme drives the accent color, ambient background tint, highlights, and activity charts together.
- Three glass modes: **Off**, **Balanced**, and **Liquid**. Liquid is the default. Reduced motion or performance mode strips blur automatically.
- Optional native **Mica** (Windows 11) or **Acrylic** (Windows 10) window transparency, off by default to keep resizing smooth.

### Extras
- Playtime analytics: 52-week heatmap, weekly activity, per-game breakdown, storage donut, and monthly recap.
- Native Discord Rich Presence.
- Controller navigation for the whole launcher.
- Instant language switching: English and ខ្មែរ (Khmer).

## Download

Grab the latest installer from the **Releases** page of this repository:

- `Zuchito Optimizer_1.7.0_x64-setup.exe`

Or build the installer yourself:

```bash
npm install
npm run tauri build
```

The NSIS installer is written to:

```
src-tauri/target/release/bundle/nsis/Zuchito Optimizer_1.7.0_x64-setup.exe
```

The portable executable is:

```
src-tauri/target/release/ZuchitoOptimizer.exe
```

> The installer is not code-signed, so Windows SmartScreen may show a warning. Choose **More info → Run anyway** only if you downloaded it from this repository.

## Build from Source

### Requirements
- **Node.js** 18+
- **Rust** toolchain (`rustup`)
- **Windows 10 / 11** with WebView2 and MSVC Build Tools

### Commands
```bash
npm install
npm run dev          # Frontend only
npm run tauri dev    # Desktop app in development
npm run tauri build  # Release build + installer
```

### Project layout
```
src/                  React + TypeScript UI
src-tauri/src/        Rust backend, scanner, optimizer, capture
src-tauri/icons/      App and installer icons
docs/screenshots/     README screenshots
website/              Marketing site (not part of the desktop build)
```

## Tech Stack

- **Shell and backend:** Tauri v2, Rust, Win32 APIs, `sysinfo`
- **Frontend:** React 18, TypeScript, Tailwind CSS, Framer Motion, Lucide
- **Installer:** NSIS

## Notes

- Windows tweaks require the app to run with the permissions it requests. Some settings, such as HAGS, need a reboot.
- Deep scan covers fixed drives only. Removable and network drives are skipped.
- Auto-update is disabled in this build so an upstream release cannot overwrite the rebrand.
