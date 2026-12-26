<div align="center">
  <img src="branding/logo.png" width="120" alt="GodotDroid logo" />

  <h1>GodotDroid</h1>

  <p>Run PC games built with the Godot Engine on Android.</p>

  <p>
    <a href="https://github.com/nevilledev/GodotDroid/actions/workflows/android-ci.yml">
      <img src="https://github.com/nevilledev/GodotDroid/actions/workflows/android-ci.yml/badge.svg" alt="Android CI" />
    </a>
    <a href="https://github.com/nevilledev/GodotDroid/releases">
      <img src="https://img.shields.io/github/v/release/nevilledev/GodotDroid?include_prereleases&label=release" alt="Latest Release" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
    </a>
    <a href="https://developer.android.com">
      <img src="https://img.shields.io/badge/MinSDK-26%20(Android%208.0)-green.svg" alt="Min SDK 26" />
    </a>
  </p>

  <p>
    <a href="https://github.com/nevilledev/GodotDroid/releases"><strong>Download APK</strong></a>
    &nbsp;•&nbsp;
    <a href="#build-from-source"><strong>Build from source</strong></a>
    &nbsp;•&nbsp;
    <a href="docs/ARCHITECTURE.md"><strong>Architecture</strong></a>
  </p>
</div>

---

## What it does

- **Single-folder import**: Pick a game folder and GodotDroid recursively scans subfolders, selects the main `.exe` or `.pck` (prompting if ambiguous), preserves the folder layout, and shows an import summary.
- **Matching engine cores**: Detects the game's Godot version from the PCK header and dispatches the matching `major.minor` Android runtime core with SHA-256 verification.
- **Desktop compatibility helpers**: Handles embedded Windows `.exe` PCKs, companion packs, mobile renderer overrides, and desktop-compressed textures (`.s3tc.ctex` / `.bptc.ctex`).
- **Offline Steam compatibility stub**: Replaces missing desktop Steam plugins with a local mock autoload so single-player games can start without closing at launch.
- **Touch & trackpad controls**: Provides customizable on-screen gamepad buttons, D-pad, analog stick, keyboard shortcuts, and trackpad mouse input.
- **Standalone APK export**: Repackages imported games into signed standalone Android APKs directly on the device.

> Use GodotDroid only with games you own or have permission to run and export.

---

## Quick start

1. **Install the APK**: Download the latest APK from [GitHub Releases](https://github.com/nevilledev/GodotDroid/releases) and install it on an `arm64-v8a` Android 8.0+ device.
2. **Get a core**: Open the **Core Manager** (puzzle icon in the top bar) to download the matching Godot core, or let GodotDroid prompt you on launch.
3. **Select a game folder**: Tap **`+`** and choose the folder containing the game's `.exe`/`.pck` and any companion files. Review the import summary.
4. **Play**: Tap the game card, adjust the renderer or control preset if needed, and launch.

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/empty_library.png" width="280" alt="GodotDroid empty library screen" />
</p>

---

## Compatibility

Cores are downloaded from the [`cores-latest`](https://github.com/nevilledev/GodotDroid/releases/tag/cores-latest) release (with an HTTP Range fallback to official Godot export templates).

| Godot Version | PCK Format | Core on `cores-latest` | Status |
| --- | --- | --- | --- |
| 4.7 | v4 | Not hosted | Untested |
| 4.6 (`4.6.3`) | v3 | Published (`core_4.6.zip`) | Tested on-device<sup>1</sup> |
| 4.5 (`4.5.0`) | v3 | Published (`core_4.5.zip`) | Tested on-device<sup>1</sup> |
| 4.4 (`4.4.1`) | v3 | Published (`core_4.4.zip`) | Tested on-device<sup>2</sup> |
| 4.3 (`4.3.0`) | v3 | Published (`core_4.3.zip`) | Untested |
| 4.2 (`4.2.2`) | v2 | Published (`core_4.2.zip`) | Untested |
| 4.1 (`4.1.4`) | v2 | Published (`core_4.1.zip`) | Tested on-device<sup>2</sup> |
| 4.0 (`4.0.4`) | v2 | Published (`core_4.0.zip`) | Untested |
| 3.6 (`3.6.0`) | v1 | Published (`core_3.6.zip`) | Untested |
| 3.5 (`3.5.3`) | v1 | Published (`core_3.5.zip`) | Untested |
| 3.3 (`3.3.4`) | v1 | Not hosted | Tested on-device<sup>3</sup> |
| 3.2, 3.4 | v1 | Not hosted | Untested |

<sub>
<sup>1</sup> Session logcat and screenshots exist from pre-CI local cores (`2026-10-19`); no post-CI logcat is checked into the repo.<br />
<sup>2</sup> Session logcat and screenshots exist from `2026-10-25` with SHA-256 verified cores.<br />
<sup>3</sup> Session logcat exists from `2026-10-19`, though `3.3` is not currently hosted on `cores-latest`.
</sub>

### Limitations

- **Desktop-only native plugins**: GDExtension and GDNative plugins without Android `arm64-v8a` binaries are not supported. Games requiring unsupported desktop-only GDExtensions fail at launch; legacy GDNative stubs only return default values and do not emulate real native code.
- **Online Steam features**: Only an offline **Steam compatibility stub** is included. Multiplayer, lobbies, cloud saves, achievements, and Workshop features do not work.
- **DRM & unsupported exports**: DRM-protected games, encrypted PCKs, and Godot C# / Mono (`.NET`) desktop assemblies are not supported.
- **Technical internals**: See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for process isolation, Bionic audio compatibility, PCK patching, texture remapping, and standalone APK export details.

---

<details id="build-from-source">
<summary><strong>Build from source</strong></summary>

### Prerequisites
- JDK 17
- Android SDK with Platform `android-34` and Build-Tools `34.0.0`
- Kotlin `2.0.0` / AGP `8.5.2` (managed by the Gradle wrapper)
- Python 3.8+ (optional, for `scripts/build_core_registry.py`)

### Commands

```bash
git clone https://github.com/nevilledev/GodotDroid.git
cd GodotDroid

# Run unit tests across all modules
./gradlew test

# Build debug APK (output: app/build/outputs/apk/debug/app-debug.apk)
./gradlew assembleDebug
```

### Runtime core packaging CLI

```bash
python scripts/build_core_registry.py --help
python scripts/build_core_registry.py --local-tpz /path/to/templates --output-dir ./core_release
python scripts/build_core_registry.py --versions 4.3-stable 3.6-stable --output-dir ./core_release
```

</details>

<details>
<summary><strong>Module table</strong></summary>

| Module | Purpose |
| --- | --- |
| `:app` | Jetpack Compose UI, game library, folder import, standalone boot screen |
| `:pck-inspector` | PCK/PE inspection, compatibility analysis, recursive folder scanner, virtual PCK patcher |
| `:runtime-host` | Core registry & downloader, `:godot_runner` process host, W^X loader, input bridge, compatibility stubs |
| `:overlay-controls` | Virtual gamepad, D-pad, joystick, trackpad controls, preset storage |
| `:apk-exporter` | Binary manifest patching, 4-byte ZIP alignment, on-device APK signing |
| `scripts/` | Python CLI (`build_core_registry.py`) for packaging `core_<ver>.zip` and `cores_manifest.json` |

</details>

<details>
<summary><strong>Roadmap</strong></summary>

- [x] PCK/PE inspector, compatibility analyzer, and recursive folder importer
- [x] Isolated `:godot_runner` process, exact-version core dispatch, and SHA-256 verification
- [x] Touch overlay controls, trackpad mouse emulation, and hybrid input bridge
- [x] On-device standalone APK exporter with binary AXML patching and V1/V2/V3 signing
- [x] Companion pack mounting, offline Steam compatibility stub, and desktop texture remapping
- [ ] Custom shaders and resolution scaling filters
- [ ] Dedicated Bluetooth controller profiles

</details>

---

## License

Licensed under the [MIT License](LICENSE).

Godot Engine is a trademark of the Godot Engine project / Software Freedom Conservancy. GodotDroid is an independent open-source project and is not affiliated with or endorsed by the Godot Engine project.
