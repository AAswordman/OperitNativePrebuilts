# Operit native prebuilts

Verified native build dependencies for [Operit2](https://github.com/AAswordman/Operit2).
Large libraries live in **GitHub Release assets**, not in Git history.

## Available bundles

| Dependency | Target | Configuration | Release |
| --- | --- | --- | --- |
| rusty_v8 152.2.0 | aarch64-linux-android | Android API 24, NDK 28.2.13676358, JIT + Wasm, recipe 1 | [Download](https://github.com/AAswordman/OperitNativePrebuilts/releases/tag/rusty-v8-152.2.0-android-r1) |

Each archive contains the static V8 library (with its startup snapshot), matching Rust bindings, GN arguments, a configuration/hash manifest, and upstream license notices. Android sandbox, pointer compression, caged heap and Temporal are disabled; Intl is enabled. These settings must match the consumer. This archive is not an Android APK, an iOS library, or a Windows library.

## Use from Operit2

The Android build helper reads the pinned `tools/build_scripts/v8_prebuilts.json` index in Operit2. It downloads the matching bundle on a cache miss, checks its compressed size and SHA-256, verifies the individual library/bindings/GN configuration, and configures Cargo with `RUSTY_V8_ARCHIVE`, `RUSTY_V8_ARCHIVE_SHA256` and `RUSTY_V8_SRC_BINDING_PATH`. The app's usual Android build command then works without a V8 source build. An Android NDK is still required for the app's own Rust/native code.

For manual consumers, download the exact archive listed in `index.json`, verify its SHA-256, unpack it, and point those three environment variables to the matching local files and library SHA-256 from `manifest.json`. Never mix bindings and libraries from different builds.

## Maintain

`index.json` records immutable release URLs, complete configurations, sizes and SHA-256 hashes. Configuration identity includes the V8 crate version, Rust target, Android API, NDK and GN options. Keep older assets available for older checkouts. Configuration changes get a new artifact and release revision; do not replace published bytes. These dependency releases are independent of application versions and application incremental patches.

Recipe snapshots and provenance are under `recipes/`. They are reference copies of Operit2 build helpers, intended to run inside its checkout layout. To rebuild, use the Android helper with explicit `--from-source` and the matching NDK, then run `package_v8_prebuilt.py` with the verified cache and upstream notices. Ordinary downloads never silently trigger source compilation. The original commit used to produce the imported cache was not recorded; see `provenance.json`. Hash verification does not imply a reproducible build attestation.

Windows and other desktop V8 builds currently use upstream artifacts. Custom iOS jitless bundles and additional Android architectures will be indexed only when matching artifacts are available and verified.

## Licenses

Upstream license texts and their source URLs are under `licenses/` and in each download. V8/rusty_v8 and bundled third-party code retain their upstream licenses; this repository does not relicense them.
