# jpeg

JPEG (`libjpeg-turbo` / TurboJPEG) FFI bindings and idiomatic image encoding/decoding wrapper for [Lin](https://github.com/linlang-dev/lin) built on Lin 0.20 `core.ffi` C ABI types plus `std.ffi` C-string helpers for runtime dynamic loading (`LoadLibraryA` on Windows, `dlopen` on Linux/macOS/Unix).

基于 Lin 0.20 `core.ffi` C ABI 类型与 `std.ffi` C 字符串辅助函数的运行时动态加载 Lin 语言 JPEG (`libjpeg-turbo` / TurboJPEG) 绑定与惯用图像编解码封装库（Windows 使用 `LoadLibraryA`，Linux/macOS/Unix 使用 `dlopen`）。

---

## Features / 特性

- **Generated dynamic FFI bindings / 自动生成的动态 FFI 绑定**：`src/raw.lin` is generated directly from `headers/turbojpeg.h` using `bindgen --mode dynamic` (Lin 0.20 `core.ffi` C ABI + `std.ffi` helpers, no private runtime ABI), targeting the TurboJPEG C API compatible with both `libjpeg-turbo` 2.x and 3.x.
- **One-shot encoding & decoding / 一次性编解码**：`Encode`, `EncodeWithPitch`, `EncodeRgb`, `EncodeRgba`, `EncodeGray`, `Decode`, `DecodeRgb`, `DecodeRgba`, `DecodeGray`, `ReadHeader`.
- **Reusable contexts / 可复用上下文**：`Encoder` (`tjInitCompress`) and `Decoder` (`tjInitDecompress`) with `defer`-friendly idempotent `Close()` / `Free()`.
- **Pixel formats, quality & subsampling / 像素格式、质量与色度子采样**：Full `TJPF_*`, `TJSAMP_*`, `TJCS_*`, `TJFLAG_*` constants, `EncodeOptions`, and pure validation helpers (`PixelSize`, `ValidateQuality`, `ValidateSubsampling`, `ValidatePixelBuffer`, `HasJpegMagic`).
- **Decode resource budgets / 解码资源预算**：Default `DecodeLimits` enforces `16384` max dimension, `67_108_864` pixels, and `256 MiB` decoded pixel bytes before native decoding (`width > maxPixels / height` overflow-safe check). Use `DecodeWithLimits`, `DecodeRgbWithLimits`, `DecodeRgbaWithLimits`, `DecodeGrayWithLimits`, `ReadHeaderWithLimits`, or `Decoder.DecodeWithLimits` for custom limits; non-positive limits are rejected with `ERR_INVALID_ARGUMENT`, and exceeded budgets return `ERR_DECODE_LIMIT_EXCEEDED` before calling the C decoder.
- **Structured error handling / 结构化错误处理**：`JpegError` with TurboJPEG error codes/messages (`tjGetErrorCode` / `tjGetErrorStr2`).
- **Flexible library discovery / 灵活的动态库发现**：Runtime discovery with `LIN_JPEG_LIB` environment variable override and `LoadLibraryFrom(path)`.

---

## Binding Generation / 绑定生成命令

`src/raw.lin` is generated from [headers/turbojpeg.h](headers/turbojpeg.h) using [`bindgen`](https://github.com/lin-community/bindgen):

```bash
bindgen --mode dynamic \
  --input headers/turbojpeg.h \
  --output src/raw.lin \
  --lib turbojpeg \
  --libs "libturbojpeg.dll,turbojpeg.dll,libturbojpeg.so.0,libturbojpeg.0.dylib" \
  --env LIN_JPEG_LIB \
  --allow-prefix tj,TJ \
  --block-prefix tj3 \
  --rename keep
```

---

## Installing libjpeg-turbo Shared Library / 安装 libjpeg-turbo 动态库

This package loads `libturbojpeg` at runtime. If not already on your system's default library search path, install it or set `LIN_JPEG_LIB`:

### Windows (`libturbojpeg.dll` / `turbojpeg.dll`)

- **MSYS2 / UCRT64**: `pacman -S mingw-w64-ucrt-x86_64-libjpeg-turbo`
- **vcpkg**: `vcpkg install libjpeg-turbo:x64-windows`
- **Explicit path**:
  ```powershell
  $env:LIN_JPEG_LIB = "C:\path\to\libturbojpeg.dll"
  ```

### Linux (`libturbojpeg.so.0` / `libturbojpeg.so`)

- **Debian / Ubuntu**:
  ```bash
  sudo apt-get update && sudo apt-get install -y libturbojpeg0-dev
  ```
- **Fedora / RHEL**: `sudo dnf install -y turbojpeg`
- **Arch Linux**: `sudo pacman -S libjpeg-turbo`
- **Alpine Linux**: `apk add libjpeg-turbo`

### macOS (`libturbojpeg.0.dylib` / `libturbojpeg.dylib`)

```bash
brew install jpeg-turbo
```

Homebrew installs `jpeg-turbo` keg-only (not linked into `/opt/homebrew/lib` or `/usr/local/lib`). The loader searches the standard keg-only prefix paths (`/opt/homebrew/opt/jpeg-turbo/lib` on Apple Silicon, `/usr/local/opt/jpeg-turbo/lib` on Intel) automatically; if your prefix differs, set:

```bash
export LIN_JPEG_LIB="$(brew --prefix jpeg-turbo)/lib/libturbojpeg.dylib"
```

---

## Quick Start / 快速上手

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/jpeg" = "0.1.1"
```

Example:

```lin
import jpeg

fun Main() -> Unit ! jpeg.JpegError {
	// One-shot RGB encoding & decoding
	let rgb: List[U8] = [
		255, 0, 0, 0, 255, 0,
		0, 0, 255, 255, 255, 255,
	]
	let encoded = try jpeg.EncodeRgb(rgb, 2, 2, 90)
	let header = try jpeg.ReadHeader(encoded)
	let decoded = try jpeg.DecodeRgb(encoded)
	Println("JPEG: " + I64ToString(header.width as I64) + "x" + I64ToString(header.height as I64) + " (" + header.SubsamplingName() + ")")
	Println("Decoded bytes: " + I64ToString(decoded.ByteLen()))
	.Ok(.())
}
```

---

## Development & Testing / 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
```

- Offline unit tests (constants, pixel format/subsampling helpers, quality/dimension/buffer validation, error types, candidate path resolution, decode budget/overflow/malformed-header adversarial tests) always run without requiring `libturbojpeg`.
- End-to-end RGB/RGBA/grayscale encoding, header inspection, decoding, decode-limit enforcement, and reusable `Encoder`/`Decoder` tests automatically run whenever `libturbojpeg` is available on the host (or via `LIN_JPEG_LIB`).

## License

[Apache-2.0](LICENSE)
