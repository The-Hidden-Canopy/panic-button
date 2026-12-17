# PANIC BUTTON

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Français](README.fr.md)

### English overview

Panic Button is a local Windows party app that turns everyday mishaps into absurd mock emergencies. The maps, alerts, and incident reports are simulated, even when the pizza really is late.

### 简体中文

Panic Button 是一款在 Windows 本地运行的派对应用，把日常小麻烦演成一本正经的荒诞警情。地图、警报和事件报告都是模拟的，就算披萨真的迟到了。

### 日本語

Panic Button は、日常の小さなトラブルを大げさな模擬緊急事態に変える、Windows 向けのローカルパーティーアプリです。ピザが本当に遅れていても、地図や警報、状況報告はすべてフィクションです。

### Français

Panic Button est une application de fête qui tourne en local sur Windows. Elle transforme les petits tracas du quotidien en crises absurdes. Cartes, alertes et rapports sont fictifs, même si la pizza est vraiment en retard.

> A wildly overproduced emergency command center for ordinary problems.

`CRITICAL INCIDENT: PIZZA 14 MINUTES LATE.`

Panic Button is a local-first Windows desktop party app for turning mundane inconveniences into absurd incident-response operations. It provides a theatrical dashboard with a synthetic tactical map, fake situation reports, resource allocation, live timelines, escalating alerts, and a red button that should probably not be pressed.

## Current build

The repository contains a working engineering build:

- React + TypeScript command-center UI.
- Tauri 2 native desktop shell.
- Native `Ctrl + Shift + P` global shortcut in Tauri builds.
- Browser preview fallback with the same shortcut.
- Safe `Esc` emergency exit.
- Automatic incident progression and stabilization.
- Synthetic map and simulated satellite imagery labels.
- Situation reports, resource allocation, timeline, and replay state.
- Deterministic incident kernel with explicit lifecycle, virtual monotonic time, seeded random streams, journal-first events, bounded operator actions, and replay digest verification.
- Scenario editor with validation, JSON preview, draft persistence, import, export, and preview activation.
- Strict data-only scenario-pack validation with unsafe-field, path, asset, duration, and reference checks.
- Versioned, checksummed local storage with backup fallback and interrupted-run recovery.
- Hotkey debounce plus configurable post-incident cooldown.
- Scenario-pack byte limits, duplicate-id checks, safe path checks, and SHA-256 manifest validation.
- Optional Ed25519 pack signature verification and app-version compatibility checks.
- Native Tauri SQLite persistence with incident/event/trusted-signer tables and browser fallback.
- Optional full-screen simulated surveillance mirrors on secondary displays.
- Local procedural alert audio with captions; no runtime media fetches.
- Local replay persistence and replay JSON export.
- Local settings for sound, reduced motion, display behavior, and duration.
- Ten built-in scenarios covering mundane household, office, delivery, and device incidents.
- Automated Vitest coverage for the incident engine and pack validator.

The browser preview uses versioned/checksummed local storage for compatibility. Packaged Tauri builds append the authoritative incident journal to native SQLite and persist explicit signer trust states. Signed pack verification and secondary-display mirrors are supported; code signing and clean-machine acceptance remain external release gates.

This is deliberately theatrical: it does not lock the computer, disable Windows controls, execute scenario code, or make network requests at runtime.

## Run the browser preview

```powershell
npm install
npm run dev
```

Open `http://127.0.0.1:4173`, then press the red button or `Ctrl + Shift + P`.

## Run the Tauri desktop shell

```powershell
npm install
npm run tauri:dev
```

The native shell registers `CommandOrControl+Shift+P` through Tauri's global shortcut plugin. Generic USB buttons that emit that keyboard shortcut work without vendor-specific drivers.

## Build checks

```powershell
npm run verify
cargo fmt --check --manifest-path src-tauri/Cargo.toml
cargo check --manifest-path src-tauri/Cargo.toml
npm run tauri:build
```

The claim-by-claim status of the docuseries gates is recorded in
[docs/acceptance-matrix.md](docs/acceptance-matrix.md). Automated checks prove
the kernel, pack boundary, replay logic, and build artifacts; clean-machine,
multi-monitor, physical-button, and code-signing checks remain host or release
operations rather than claims made by the source tree.

`npm run tauri:build` produces a Windows executable and an NSIS current-user installer under `src-tauri/target/release/bundle/`.

## Project map

```text
src/
  App.tsx                 command center, timeline, reports, editor, settings
  data/scenarios.ts       built-in scenario pack
  lib/incidentEngine.ts   compatibility helpers for the dashboard
  lib/deterministicRuntime.ts journal-first reducer, clock, PRNG, graph, and replay
  lib/audio.ts             offline procedural cues and caption-compatible output
  lib/native.ts           Tauri/browser trigger boundary
  lib/storage.ts          versioned settings, drafts, replays, recovery markers
  lib/triggerGuard.ts     debounce and post-incident cooldown gate
  styles.css              retro disaster-broadcast visual system
src-tauri/
  src/lib.rs              native shell and global shortcut registration
  tauri.conf.json         desktop window and security policy
scripts/
  generate-icon.mjs       reproducible local Windows icon generation
docs/
  panic-button-engineering-spec.md
  acceptance-matrix.md
```

## Safety and privacy

- Local/offline by default.
- No accounts, analytics, telemetry, or external map tiles.
- Scenario packs are data-only JSON; executable content is not supported.
- `Esc` is always the emergency exit.
- Full-screen theatrics remain inside the app window and do not alter the Windows shell.
- All map and satellite imagery is synthetic and labeled as simulated.

## License

MIT. Copyright Hidden Canopy.
