# jpeg

[English](README.md) | 简体中文

基于 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`、`core.ffi` C ABI 类型、`std.ffi` C 字符串辅助函数以及 `lin-community/dynload`（`>=0.1.7`）的运行时动态加载 JPEG（`libjpeg-turbo` / TurboJPEG）绑定与惯用图像编解码封装库（Windows 使用 `LoadLibraryA`，Linux/macOS/Unix 使用 `dlopen`）。

---

## 特性

- **自动生成的动态 FFI 绑定**：`src/raw.lin` 由 `bindgen --mode dynamic` 直接从 `headers/turbojpeg.h` 生成（基于 `core.ffi` C ABI、`std.ffi` 与 `dynload`，无私有运行时 ABI），兼容 `libjpeg-turbo` 2.x 与 3.x 的 TurboJPEG C API。
- **一次性编解码**：`Encode`、`EncodeWithPitch`、`EncodeRgb`、`EncodeRgba`、`EncodeGray`、`Decode`、`DecodeRgb`、`DecodeRgba`、`DecodeGray`、`ReadHeader`。
- **可复用上下文**：`Encoder`（`tjInitCompress`）与 `Decoder`（`tjInitDecompress`）提供适合 `defer` 的幂等 `Close()` / `Free()`。
- **像素格式、质量与色度子采样**：完整 `TJPF_*`、`TJSAMP_*`、`TJCS_*`、`TJFLAG_*` 常量、`EncodeOptions` 及纯校验辅助函数（`PixelSize`、`ValidateQuality`、`ValidateSubsampling`、`ValidatePixelBuffer`、`HasJpegMagic`）。
- **解码资源预算**：默认 `DecodeLimits` 在调用原生解码器前强制限制最大边长 `16384`、最大像素数 `67_108_864` 与解码后字节上限 `256 MiB`（溢出安全的 `width > maxPixels / height` 校验）。可通过 `DecodeWithLimits`、`DecodeRgbWithLimits`、`DecodeRgbaWithLimits`、`DecodeGrayWithLimits`、`ReadHeaderWithLimits` 或 `Decoder.DecodeWithLimits` 自定义上限；非正限制返回 `ERR_INVALID_ARGUMENT`，超限返回 `ERR_DECODE_LIMIT_EXCEEDED`。
- **结构化错误处理**：`JpegError` 封装 TurboJPEG 错误码与消息（`tjGetErrorCode` / `tjGetErrorStr2`）。
- **灵活的动态库发现**：支持 `LIN_JPEG_LIB` 环境变量覆盖与 `LoadLibraryFrom(path)`。

---

## 绑定生成命令

`src/raw.lin` 通过 [`bindgen`](https://github.com/lin-community/bindgen) 从 [headers/turbojpeg.h](headers/turbojpeg.h) 生成：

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

## 安装 libjpeg-turbo 动态库

本包在运行时动态加载 `libturbojpeg`。若系统默认动态库搜索路径中尚未安装，请按平台安装或设置 `LIN_JPEG_LIB`：

### Windows（`libturbojpeg.dll` / `turbojpeg.dll`）

- **MSYS2 / UCRT64**：`pacman -S mingw-w64-ucrt-x86_64-libjpeg-turbo`
- **vcpkg**：`vcpkg install libjpeg-turbo:x64-windows`
- **显式指定路径**：
  ```powershell
  $env:LIN_JPEG_LIB = "C:\path\to\libturbojpeg.dll"
  ```

### Linux（`libturbojpeg.so.0` / `libturbojpeg.so`）

- **Debian / Ubuntu**：
  ```bash
  sudo apt-get update && sudo apt-get install -y libturbojpeg0-dev
  ```
- **Fedora / RHEL**：`sudo dnf install -y turbojpeg`
- **Arch Linux**：`sudo pacman -S libjpeg-turbo`
- **Alpine Linux**：`apk add libjpeg-turbo`

### macOS（`libturbojpeg.0.dylib` / `libturbojpeg.dylib`）

```bash
brew install jpeg-turbo
```

Homebrew 默认以 keg-only 方式安装 `jpeg-turbo`（不链接到 `/opt/homebrew/lib` 或 `/usr/local/lib`）。加载器会自动探测标准 keg-only 路径（Apple Silicon 为 `/opt/homebrew/opt/jpeg-turbo/lib`，Intel 为 `/usr/local/opt/jpeg-turbo/lib`）；如前缀不同请手动设置：

```bash
export LIN_JPEG_LIB="$(brew --prefix jpeg-turbo)/lib/libturbojpeg.dylib"
```

---

## 快速上手

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/jpeg" = "0.1.6"
```

示例：

```lin
import jpeg

fun Main() -> Unit ! jpeg.JpegError {
	// 一次性 RGB 编解码
	let rgb: List[U8] = [
		255, 0, 0, 0, 255, 0,
		0, 0, 255, 255, 255, 255,
	]
	let encoded = try jpeg.EncodeRgb(rgb, 2, 2, 90)
	let header = try jpeg.ReadHeader(encoded)
	let decoded = try jpeg.DecodeRgb(encoded)
	Println("JPEG: " + header.width.ToString() + "x" + header.height.ToString() + " (" + header.SubsamplingName() + ")")
	Println("Decoded bytes: " + decoded.ByteLen().ToString())
	.Ok(.())
}
```

---

## 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

- 离线单元测试（常量、像素格式/子采样辅助函数、质量/尺寸/缓冲校验、错误类型、候选路径解析、解码预算/溢出/畸形头对抗测试）无需 `libturbojpeg` 即可运行。
- 内置无头 `@Bench` 基准测试套件，便于离线跟踪性能回归。
- 端到端 RGB/RGBA/灰度编解码、头信息解析、解码限额执行以及可复用 `Encoder`/`Decoder` 测试会在检测到系统 `libturbojpeg`（或设置了 `LIN_JPEG_LIB`）时自动执行。

## 许可证

[Apache-2.0](LICENSE)
