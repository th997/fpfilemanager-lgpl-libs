# FP File Manager — Pure LGPL-2.1 Media Libraries (`libmpv` / `FFmpeg`)

This public repository publishes the **pure LGPL-2.1** dynamic `libmpv` and `FFmpeg` binaries, corresponding open-source archives, and build recipes used by **FP File Manager** (`dev.th.fpfilemanager`), in compliance with Section 6 of the GNU Lesser General Public License v2.1 (`LGPL-2.1`).

No proprietary application source code is contained in this repository.

## Release `v1.0.0` Contents

- **Android (16 KB ELF page-aligned, without MbedTLS / `--enable-version3`)**:
  - `full-arm64-v8a.jar`, `full-armeabi-v7a.jar`, `full-x86_64.jar`, `full-x86.jar`
  - `sources-android-lgpl21.tar.gz`
- **iOS & macOS (dynamic Universal XCFrameworks using Apple SecureTransport, without MbedTLS / `--enable-version3`)**:
  - `ios-lgpl21-xcframeworks.tar.gz`, `macos-lgpl21-xcframeworks.tar.gz`
  - `sources-apple-lgpl21-manifest.tar.gz`
- **Windows x64 (`FFmpeg n6.1.6` with Windows Schannel + `mpv v0.36.0`, static MinGW runtime)**:
  - `mpv-dev-lgpl21-x86_64.7z`
  - `sources-windows-x64-lgpl21.tar.gz`
- **Linux x64 (`FFmpeg n7.1` + `mpv v0.39.0` with `$ORIGIN` RPATH)**:
  - `libmpv-lgpl21-linux-x64.tar.gz`
  - `sources-linux-x64-lgpl21.tar.gz`
- **Verification**: `CHECKSUMS.txt` and [`build-libmpv-lgpl.yml`](build-libmpv-lgpl.yml).
