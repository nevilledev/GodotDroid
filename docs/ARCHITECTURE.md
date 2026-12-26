# GodotDroid Architecture

This document covers the low-level runtime, binary parsing, and compatibility internals behind GodotDroid. For installation and everyday usage, see [README.md](../README.md).

## Module Layout

| Module | Responsibility | Key Components |
| --- | --- | --- |
| `:app` | Jetpack Compose UI, game library storage, folder import, standalone boot screen | `GameLibraryScreen`, `GameInspectorSheet`, `CoreManagerSheet`, `ApkExportSheet`, `GameFolderImporter`, `GameLibraryRepository`, `StandaloneBootManager` |
| `:pck-inspector` | Binary inspection (PCK and Windows PE), compatibility analysis, recursive folder scanner, virtual PCK patching | `PckBinaryInspector`, `PeHeaderParser`, `PeEncryptionKeyScanner`, `ProjectConfigParser`, `ExtensionConfigParser`, `GameCompatibilityAnalyzer`, `GameFolderScanner`, `PckVirtualPatcher` |
| `:runtime-host` | Core provisioning, isolated runner activity, W^X dynamic loading, input bridge, compatibility stubs | `CoreManager`, `OfficialTpzRangeDownloader`, `DynamicGodotLoader`, `RuntimePatchInjector`, `CompanionPackMounterGenerator`, `PluginCompatManager`, `SteamStubGenerator`, `GodotInputBridge`, `GodotRunnerActivity`, `libgodot_compat.so`, `libgdnative_stub.so` |
| `:overlay-controls` | Virtual gamepad, D-pad, joystick, trackpad controls, preset persistence | `TouchControlsOverlay`, `VirtualJoystick`, `VirtualDpad`, `VirtualButtonView`, `DefaultControlPresets`, `TouchLayoutRepository` |
| `:apk-exporter` | On-device standalone APK repackaging, binary manifest rewriting, ZIP alignment, signing | `StandaloneApkExporter`, `AxmlManifestPatcher`, `ZipAlignedApkBuilder`, `ApkSignerEngine`, `StandaloneConfig` |

## Isolated Process & W^X Dynamic Loading

- **Process isolation**: Game execution runs in `android:process=":godot_runner"` inside `GodotRunnerActivity`. Exiting a game terminates the runner process with `android.os.Process.killProcess`, avoiding stale static JNI state across sessions.
- **W^X staging**: On Android 10–14+ (SELinux / W^X enforcement), extracted `godot-lib.dex` and `libgodot_android.so` files are staged in app-private storage and marked `setReadOnly()` before creating `DexClassLoader`.
- **Integrity verification**: Before loading a core, `DynamicGodotLoader` calls `verifyCoreIntegrity` to verify the SHA-256 hash of `libgodot_android.so` against its core manifest.
- **Exact major.minor core dispatch**: `GodotRunnerActivity` reads the engine version from the PCK header and requests a matching core (`major.minor`). It does not fall back to an incompatible major/minor core version.

## Android Bionic Recursive Mutex Compatibility (`libgodot_compat.so`)

On newer Android releases, Bionic enforces an 11-bit counter limit on recursive mutexes (`MUTEX_COUNTER_MASK = 2047`). Under heavy audio activity, Godot 3's `AudioDriverOpenSL` mixer thread can exceed this depth, causing `pthread_mutex_lock` to return `EAGAIN`. LLVM's `libc++_shared.so` treats non-zero returns from recursive mutex locks as fatal and throws `std::__ndk1::system_error`, aborting the process.

`libgodot_compat.so` mitigates this at load time:
- Uses `dl_iterate_phdr` to locate loaded `libgodot_android.so` and `libc++_shared.so` program headers.
- Scans `.rela.plt` and `.rela.dyn` relocation entries across 4 KB and 16 KB page sizes.
- Replaces GOT slots for `pthread_mutex_lock` and `pthread_mutex_trylock` with interceptors that convert `EAGAIN` to `0` when the calling thread already owns the mutex.

## Dual-Source Runtime Core Delivery

`CoreManager` provisions runtime cores (`libgodot_android.so`, `libc++_shared.so`, and `godot-lib.dex`) from two sources:

1. **Pre-packaged registry (`cores-latest`)**: Downloads `cores_manifest.json` and the matching `core_<version>.zip` from GitHub Releases and verifies the archive SHA-256 digest before installing. Custom registry base URLs are restricted to debuggable builds.
2. **Official Godot TPZ fallback (`OfficialTpzRangeDownloader`)**: When a requested core is not hosted or fails to download from the registry, `OfficialTpzRangeDownloader` queries official Godot export template `.tpz` archives via HTTP `Range` requests, reads the ZIP central directory, and streams/decompresses only `templates/android_release.apk` rather than downloading the full export template archive.

## PCK Parsing & Virtual File Patching

`PckBinaryInspector` reads standalone `.pck` archives and embedded PCK payloads inside Windows PE `.exe` files without loading the full archive into memory:

- **PCK Format v1 (Godot 3.x)**: 32-byte directory entry metadata (8-byte offset + 8-byte size + 16-byte MD5) with unpadded path strings.
- **PCK Format v2 (Godot 4.0–4.3)**: 36-byte metadata (adding 4-byte flags) with 4-byte aligned path strings.
- **PCK Format v3+ (Godot 4.4+)**: Relative `fileBase` and explicit `directoryOffset` header fields with 4-byte aligned paths.

`PckVirtualPatcher` updates packages by rewriting directory table entries and appending injected payloads (`res://override.cfg`, compatibility scripts, and rewritten `.gdextension`/`.gdnlib` configs) rather than extracting every asset to disk.

## Companion Packs & Desktop-Only Native Plugins

- **Folder import**: `GameFolderImporter` uses Android Storage Access Framework (`ACTION_OPEN_DOCUMENT_TREE`) with `takePersistableUriPermission`, recursively scans subfolders with `GameFolderScanner`, preserves relative directory structure in app-private storage, and skips common Windows installer/redistributable junk.
- **Companion mounting**: `CompanionPackMounterGenerator` creates `godotdroid_companion_mount.gd` to mount sibling `.pck` / `.zip` companion packs via `ProjectSettings.load_resource_pack()`.
- **Plugin handling**: `PluginCompatManager` rewrites `.gdextension` (Godot 4) and `.gdnlib` (Godot 3) configs to point at bundled Android `arm64-v8a` libraries when present. For unsupported desktop-only GDExtension DLLs (excluding Steam), `GodotRunnerActivity` stops launch with an error message. For legacy GDNative desktop libraries, `RuntimePatchInjector` stages `libgdnative_stub.so` and GDScript stub resources to prevent immediate nil-call crashes, though real native logic is not emulated.

## Desktop-to-Mobile Rendering & Texture Compatibility

- **Renderer overrides**: `RuntimePatchInjector` generates `override.cfg` (mirrored to the active working directory) with mobile renderer settings (`mobile`/`vulkan` or `gl_compatibility`/`opengl3` for Godot 4, `GLES3`/`GLES2` for Godot 3).
- **Desktop VRAM textures (`.s3tc.ctex`, `.bptc.ctex`)**: Desktop exports often emit conditional `path.s3tc="..."` or `path.bptc="..."` entries in `.import` files without an unconditional `path="..."` fallback. Because Android reports ETC2/ASTC instead of S3TC/BPTC by default, Godot can fail to load the imported texture and abort scene loading. GodotDroid adds `_custom_features="s3tc,bptc"` to `override.cfg` and uses `PckVirtualPatcher.normalizeDesktopTextureImports` to perform an in-place, fixed-length (11-byte) rewrite of `path.s3tc="` and `path.bptc="` to `path=     "` inside `.import` entries without altering directory offsets or file sizes.

## Steam Compatibility Stub

When a package includes a desktop Steam extension, `steam_api` sibling libraries, `steam_appid.txt`, or Steam helper scripts, `GameCompatibilityAnalyzer` flags it so `GodotRunnerActivity` skips the fatal missing-plugin guard and enables `SteamStubGenerator`. The generated `godotdroid_steam_stub.gd` autoload returns local mock responses (initialization status, mock ID, persona name) so single-player games can boot. **Online Steam features** (multiplayer, lobbies, cloud saves, achievements, workshop) are not implemented.

## Touch Controls & Hybrid Input Dispatch

`GodotInputBridge` converts touch overlay controls and PC trackpad gestures into engine input via:
1. Reflection calls into `org.godotengine.godot.GodotLib` (`joybutton`, `joyaxis`, `key`, `touch`).
2. Synthetic Android `MotionEvent` and `KeyEvent` dispatch (`SOURCE_GAMEPAD`, `SOURCE_KEYBOARD`, `SOURCE_MOUSE`) to the active render view.

## Standalone APK Exporter (`:apk-exporter`)

`StandaloneApkExporter` repackages an imported game into an independent APK:
- **`AxmlManifestPatcher`**: Patches package ID and app label directly in compiled Android Binary XML.
- **`ZipAlignedApkBuilder`**: Aligns uncompressed entries (including `assets/main.pck`) on 4-byte boundaries.
- **`ApkSignerEngine`**: Generates a self-signed RSA-2048 keypair and signs with Android's `apksig` library (V1/V2/V3).
- **`StandaloneBootManager`**: Reads `assets/standalone_config.json` on first run to extract game assets and launch straight into `:godot_runner`.
