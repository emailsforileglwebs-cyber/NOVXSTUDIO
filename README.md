<p align="center">
  <img src="assets/icons/rustudio-256.png" width="128" alt="NOVXSTUDIO icon">
</p>

<h1 align="center">NOVXSTUDIO</h1>

**NOVXSTUDIO** is a fork of [Rustudio](https://github.com/rustudio-org/rustudio) — a native Roblox Studio editor written in Rust — focused on running well on low-end Android phones and tablets.

It opens, edits and saves Roblox places, presses Play with real Luau, physics, characters and GUIs, and keeps the same GPL-3.0 license and copyright attribution as the upstream project.

> **Fork repository and releases:** [github.com/emailsforileglwebs-cyber/NOVXSTUDIO](https://github.com/emailsforileglwebs-cyber/NOVXSTUDIO)
> **Android APK downloads:** [NOVXSTUDIO Releases](https://github.com/emailsforileglwebs-cyber/NOVXSTUDIO/releases)
> Upstream Rustudio remains at [github.com/rustudio-org/rustudio](https://github.com/rustudio-org/rustudio); upstream desktop/web/iOS builds and documentation are not modified or endorsed by this fork.

## What's new in NOVXSTUDIO

### Low-end Android optimizations

This fork targets budget Android hardware (2–4 GB RAM, 32-bit processes, weak GPUs and high-refresh displays) with conservative defaults and less per-frame overhead:

- **Cached Android memory checks:** total RAM (`/proc/meminfo` `MemTotal`) is read once and reused, low-RAM classification is a cached device-capability check, and the combined Java + `/proc/meminfo` low-memory probe is cached for 2 seconds instead of running several times per frame. The CoreScripts path reuses the same classification instead of parsing `/proc/meminfo` again.
- **Cached Android `ActivityManager.MemoryInfo`:** `RustudioActivity` caches Java memory info for 5 seconds and reuses it for `isLowMemory`, `getAvailableMemoryMb` and `onTrimMemory`.
- **60 Hz display preference on low-RAM devices:** on low-RAM Android devices the activity selects the display mode with the same panel resolution closest to 60 Hz, avoiding the GPU cost of 90/120 Hz output while keeping resolution intact.
- **Lower 3D resolution on weak hardware:** Android 3D DPR is capped at **1.0×** on ≤ 4 GB or 32-bit devices and **1.25×** on normal Android devices. Thermal caps are tightened to **1.25×** (Moderate), **1.0×** (Severe) and **0.85×** (Critical).
- **Cheaper automatic quality:** Automatic quality on low-RAM Android caps at **L6** instead of L10, staying on the low-detail fast path with volumetric clouds disabled. Normal-RAM Android keeps L15; desktop keeps L21.
- **Low-RAM Android manual defaults:** 3D resolution **75 %**, shading **Low**, shadows **Off**, grass **Off**, bloom **Off**, and **FIFO** presentation. Normal-RAM Android defaults use 100 % resolution, Medium shading, Reduced shadows, Reduced grass, bloom On and Mailbox presentation.
- **Tighter particle overdraw budgets:** low-RAM Android uses a lower per-profile overdraw budget (`12 + 36 × t`, manual default **64**) to protect fill rate.
- **GPU capability lookup deduplicated:** render quality uses the shared cached platform RAM helpers instead of maintaining a second Android RAM parser.

### NOVXSTUDIO branding and updater

- The visible editor UI, start page, About dialog, window titles, Android app label/notifications/files provider/clipboard, iOS display name and Web pages/messages now read **NOVXSTUDIO**.
- Android APK outputs and release artifacts are named **`NOVXSTUDIO-<version>-<abi>.apk`** (for example `NOVXSTUDIO-0.12.0-arm64-v8a.apk`) instead of `rustudio-*.apk`.
- The in-app updater now checks **NOVXSTUDIO's GitHub Releases** instead of the upstream Rustudio feed. Android updates only accept `NOVXSTUDIO-*.apk` assets matching the device ABI (with `-universal.apk` fallback where supported) and verify the download against the release's `SHA256SUMS`; an upstream Rustudio APK is never selected.
- Internal compatibility names were deliberately kept: Android package `io.github.rippelz.rustudio`, `RustudioActivity`/`RustudioDocumentsProvider`/`KeepAliveService`, JNI symbols, persisted settings keys, plugin IDs, asset attributes, LAN discovery protocol identifiers and storage directories keep their existing names so upgrades retain data. LAN display names now use `NOVXSTUDIO - …` while still accepting the old `Rustudio - …` prefix.
- The README and visible build/release naming were rewritten for NOVXSTUDIO.

## Features

- **Editor:** Explorer, Properties, Output, Asset Manager, move/scale/rotate tools, native 2D `ScreenGui` editing gizmos, Animation Editor, terrain brushes, pop-out panels, Command Palette, Auto-Recovery, undo/redo, cross-platform Studio clipboard interop, and Studio-style menus and shortcuts.
- **Script Editor:** syntax highlighting, Roblox Studio Code Assist autocomplete, optional Vim mode, and a live Luau Bytecode & Native CodeGen inspector.
- **Mobile & Touch:** native Android and iOS apps plus a touch-ready Web UI, with a dedicated Mobile UI, Virtual Cursor, Virtual Keyboard, touch editing and keyboard/mouse support.
- **Files & File Sync:** `.rbxl`/`.rbxlx` places, `.rbxm`/`.rbxmx` models, FBX/OBJ import, project folders, and live Rojo/Argon File Sync.
- **Play & Multiplayer:** Play/Run with real Luau, physics, characters and GUIs; Server & Clients local multi-client playtesting; Device Simulator; remotes, sounds, tweens and teleports.
- **Rendering:** wgpu (Vulkan, Metal, DX12, OpenGL ES, WebGPU/WebGL2) with lighting, shadows, sky, atmosphere, particles, materials, meshes, terrain, and optional ReShade FX on desktop.
- **Plugins, Addons & Toolbox:** Studio plugins (local or Creator Store), built-in themes and Luau/declarative addons, and Creator Store/inventory search.
- **Roblox account & Team Create:** open, save and publish places, load assets and use Team Create where supported by the underlying Rustudio engine.
- **AI Assistant & MCP server:** built-in Assistant and MCP server for external agents.
- **Profiler:** MicroProfiler, Pixel Path Inspector and CLI captures.

## Install

### Android (9+)

Download the APK from [NOVXSTUDIO Releases](https://github.com/emailsforileglwebs-cyber/NOVXSTUDIO/releases):

- `NOVXSTUDIO-<version>-arm64-v8a.apk` — most 64-bit phones and tablets (recommended).
- `NOVXSTUDIO-<version>-armeabi-v7a.apk` — 32-bit ARM devices.
- `NOVXSTUDIO-<version>-x86_64.apk` — emulators/Chromebooks.
- `NOVXSTUDIO-<version>-universal.apk` — arm64-v8a + x86_64 (built on request by the Android APK workflow).

The Android package ID remains `io.github.rippelz.rustudio` for compatibility with existing Rustudio-style app data. However, **v0.11.4 and earlier releases were signed with an ephemeral CI debug key**, so installing v0.12.0+ over v0.11.4 may require uninstalling the old app once if Android reports a signature mismatch. **NOVXSTUDIO v0.12.0 and later releases are signed with a persistent repository release key** (stored in the repository's Actions secrets `ANDROID_KEYSTORE_B64`, `ANDROID_KEYSTORE_PASS`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASS`) so later builds keep a stable signing identity for in-place in-app updates.

In-app updates on Android download from NOVXSTUDIO's GitHub Releases and verify `SHA256SUMS` before opening the installer.

### Desktop / iOS / Web

This fork is primarily distributed as an Android build. The desktop, iOS and web targets still build from the same sources; see the build section below. Downloadable assets are published on the [NOVXSTUDIO Releases](https://github.com/emailsforileglwebs-cyber/NOVXSTUDIO/releases) page when produced by CI.

## Build from source

You need Rust 1.95 or newer. On Debian/Ubuntu for desktop builds, install `pkg-config`, `libasound2-dev` and `libudev-dev`.

```sh
git clone https://github.com/emailsforileglwebs-cyber/NOVXSTUDIO.git
cd NOVXSTUDIO
cargo build --release --locked
./target/release/rustudio --demo
./target/release/rustudio my_place.rbxl
```

The internal binary/crate names remain `rustudio` for compatibility; the product name and package outputs are NOVXSTUDIO.

- **Android:** `tools/android/build-apk.sh` builds a signed `target/android/NOVXSTUDIO-<version>-<abi>.apk` using Android SDK 35, NDK 27 and JDK 17 (no Gradle required). Supports `--arm64`, `--arm32`, `--x86_64`, `--universal`. In CI, run the **Android APK** workflow manually (`.github/workflows/android.yml`) and upload/download the `NOVXSTUDIO-android-<abi>` artifact.
- **Linux:** extract the archive for your architecture and run `./install.sh`, or run the binary from `target/release/rustudio`.
- **macOS:** `tools/macos/bundle.sh` builds the macOS `.app` bundle (its visible name is NOVXSTUDIO).
- **iOS:** `tools/ios/bundle.sh` builds an `.ipa` on macOS (`--sim` for Simulator); the visible app display name is NOVXSTUDIO.
- **Web:** see [docs/WEB.md](docs/WEB.md).

### Studio content

On first launch NOVXSTUDIO downloads Roblox Studio's built-in content (characters, player scripts, fonts, textures, sounds; about 60 MB) from Roblox's CDN. Run `./target/release/rustudio --install-studio-content` to fetch or update it ahead of time. To reuse an existing Studio install on desktop:

```sh
export RUSTUDIO_STUDIO_DIR=~/.var/app/org.vinegarhq.Vinegar/data/vinegar/versions/version-XXXX
```

## Platforms and compatibility

| Platform | Status in this fork |
|---|---|
| Android 9+ (ARM64, ARM32, x86_64) | **Primary target** — CI-built APK, low-end optimizations, in-app updates |
| Linux x86_64 / ARM64 | Supported by upstream sources |
| Windows x86_64 | Supported by upstream sources |
| macOS 11+ | Supported by upstream sources |
| iOS / iPadOS 16+ | Supported by upstream sources; display name rebranded |
| Web (WASM) | Supported by upstream sources; visible branding rebranded |

Compatibility notes:

- **Android:** supports Vulkan and OpenGL ES 3, SAF file saving, hardware keyboards/mice, and the low-end optional optimizations described above.
- **Internal identifiers:** environment variables such as `RUSTUDIO_*`, persisted setting/plugin keys, the `io.github.rippelz.rustudio` package ID, `rustudio.toml` project config filename and storage directories under `rustudio` are intentionally unchanged to avoid losing existing projects or settings.
- **Updater override:** `RUSTUDIO_NO_UPDATE_CHECK=1` disables startup update checks; `RUSTUDIO_UPDATE_URL` can point the updater at another GitHub-release-compatible feed for testing.

## Docs

- [DEVELOPING.md](docs/DEVELOPING.md): workspace layout, command-line options and tests
- [WEB.md](docs/WEB.md): browser build and self-hosting
- [AUTH.md](docs/AUTH.md): Roblox sign-in and publishing
- [ENGINE-GAPS.md](docs/ENGINE-GAPS.md): engine API gaps
- [PROFILING.md](docs/PROFILING.md): profiler captures and CLI
- [UI-PARITY.md](docs/UI-PARITY.md): UI parity notes

Note: some upstream docs still use the upstream project name and links; they are provided as technical documentation.

## Not affiliated with Roblox

NOVXSTUDIO is an independent fork of Rustudio. It is not made, endorsed or supported by Roblox Corporation, and it is not affiliated with the upstream Rustudio maintainers beyond the GPL-3.0 license and attribution. "Roblox" and "Roblox Studio" are trademarks of Roblox Corporation.

This repository doesn't redistribute Roblox Studio or its content. Studio's built-in content is downloaded from Roblox's own CDN onto your machine on first launch.

## License and attribution

Licensed under the [GNU General Public License v3.0](LICENSE) (`GPL-3.0-only`), the same license as the upstream Rustudio project. This fork preserves upstream copyright and license notices and documents its changes in this README and repository history. Forks and derivative works must remain under GPL-3.0, preserve copyright and license notices, and clearly state any changes made. Vendored crates in `vendor/` keep their own licences.

- Upstream project: [github.com/rustudio-org/rustudio](https://github.com/rustudio-org/rustudio)
- This fork: [github.com/emailsforileglwebs-cyber/NOVXSTUDIO](https://github.com/emailsforileglwebs-cyber/NOVXSTUDIO)
