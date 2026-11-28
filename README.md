# compression-binaries

Prebuilt, self-contained shared libraries for **Brotli**, **LZ4**, and **Zstandard** across desktop and mobile platforms, built reproducibly from upstream sources via GitHub Actions.

## Upstream Versions

| Codec | Version | Notes |
| --- | --- | --- |
| Brotli | `v1.2.1` | Combined into a single shared library (`brotlicommon` + `brotlidec` + `brotlienc`); linked with `-Wl,-Bsymbolic` on Linux to avoid symbol preemption with host GTK/FreeType `libbrotlidec`. |
| LZ4 | `v1.9.4` | Compiled from `lz4.c`, `lz4hc.c`, `lz4frame.c`, `xxhash.c` (`v1.9.4` preserved for `LZ4F_preferences_t` FFI struct compatibility with `es_compression`). |
| Zstandard | `v1.6.0` | Built with multithreading enabled on desktop; linked with `-Wl,-Bsymbolic` on Linux. |

## Archive Layout

```text
linux/x86_64/{esbrotli,eslz4,eszstd}-linux64.so
linux/aarch64/{esbrotli,eslz4,eszstd}-linux64.so
macos/arm64/{esbrotli,eslz4,eszstd}-mac64.dylib
macos/x86_64/{esbrotli,eslz4,eszstd}-mac64.dylib
windows/x86_64/{esbrotli,eslz4,eszstd}-win64.dll
android/arm64-v8a/lib{esbrotli,eslz4,eszstd}-android64.so
android/armeabi-v7a/lib{esbrotli,eslz4,eszstd}-android32.so
android/x86_64/lib{esbrotli,eslz4,eszstd}-android64.so
android/x86/lib{esbrotli,eslz4,eszstd}-android32.so
```

- **Linux:** Built on Ubuntu 24.04 (`x86_64` and `aarch64`) with `-D_FORTIFY_SOURCE=2 -fstack-protector-strong -Wl,-Bsymbolic -Wl,-z,relro,-z,now`.
- **Android:** Built with Android NDK `r29` (`android-24`) and 16 KB ELF page alignment (`-Wl,-z,max-page-size=16384 -Wl,-z,common-page-size=16384`).
- **Windows:** Built with MSVC (`/O2 /MT`) with `/DYNAMICBASE /NXCOMPAT /HIGHENTROPYVA` (no external VCRuntime dependency).
