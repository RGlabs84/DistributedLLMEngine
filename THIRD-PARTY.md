# Programs, libraries and data of others in DLNE 3.0.2

They come under their own licences. DLNE's licence does not reach them. The texts are in `THIRD-PARTY-LICENSES.txt`, beside the
downloads and in this repository.

## How this list was made

- The Rust libraries: `cargo tree` over the locked versions (`Cargo.lock`) for each system a program is built for (Windows, Linux and macOS,
  x64 and ARM64), normal dependencies only. Their texts are copied from the licence files that come with each library.
- 22 of them ship no licence file. For those the standard text of the licence they name is given.
- The rest (engines, the AppImage start program, data, fonts) comes from the build scripts of the release, the contents of the last
  release archives (3.0.1) and the licence files of each project.

## The `dlne` program

155 Rust libraries, under licences such as MIT, Apache 2.0, BSD, ISC, Zlib and Unicode, and these:

- **GeoNames** place names (<https://www.geonames.org>), licensed **CC BY 4.0**, cut down to towns of 3000 people or more.
- Character tables made from **Python** 3.12 and **Unicode** 15.0.
- The **Rust** standard library; on Windows also the **MinGW-w64** runtime.

`adler2 2.0.1`, `aead 0.5.2`, `aes 0.8.4`, `aes-gcm 0.10.3`, `aho-corasick 1.1.5`, `atomic-waker 1.1.2`, `base64 0.22.1`, `bcrypt 0.17.1`, `bitflags 2.13.2`, `block-buffer 0.10.4`, `blowfish 0.9.1`, `bumpalo 3.20.4`, `byteorder 1.5.1`, `bytes 1.12.2`, `cfg-if 1.0.5`, `chacha20 0.9.1`, `chacha20poly1305 0.10.1`, `chrono 0.4.46`, `cipher 0.4.4`, `core-foundation 0.10.1`, `core-foundation-sys 0.8.7`, `cpufeatures 0.2.17`, `crc32fast 1.5.6`, `crypto-common 0.1.7`, `ctr 0.9.2`, `curve25519-dalek 4.1.3`, `curve25519-dalek-derive 0.1.1`, `data-encoding 2.11.1`, `digest 0.10.7`, `ed25519 2.2.3`, `ed25519-dalek 2.2.0`, `equivalent 1.0.3`, `errno 0.3.15`, `flate2 1.1.11`, `foldhash 0.2.0`, `fs4 0.13.1`, `futures-core 0.3.34`, `futures-sink 0.3.34`, `futures-task 0.3.34`, `futures-util 0.3.34`, `generic-array 0.14.7`, `getrandom 0.2.17`, `getrandom 0.3.4`, `ghash 0.5.1`, `hashbrown 0.17.2`, `hkdf 0.12.4`, `hmac 0.12.1`, `http 1.6.0`, `http-body 1.1.0`, `httparse 1.10.1`, `httpdate 1.0.4`, `hyper 1.13.1`, `hyper-util 0.1.22`, `iana-time-zone 0.1.65`, `if-addrs 0.13.4`, `indexmap 2.15.0`, `inout 0.1.4`, `itoa 1.0.19`, `libc 0.2.192`, `libz-sys 1.1.33`, `linux-raw-sys 0.12.1`, `log 0.4.35`, `memchr 2.8.4`, `miniz_oxide 0.9.1`, `mio 1.2.6`, `ntapi 0.4.3`, `num-bigint 0.4.8`, `num-integer 0.1.47`, `num-traits 0.2.19`, `objc2-core-foundation 0.3.2`, `objc2-io-kit 0.3.2`, `once_cell 1.21.4`, `opaque-debug 0.3.1`, `openssl-probe 0.2.2`, `pin-project-lite 0.2.19`, `poly1305 0.8.0`, `polyval 0.6.2`, `ppv-lite86 0.2.21`, `proc-macro2 1.0.107`, `quote 1.0.47`, `rand 0.9.5`, `rand_chacha 0.9.0`, `rand_core 0.6.4`, `rand_core 0.9.5`, `regex 1.13.2`, `regex-automata 0.4.19`, `regex-syntax 0.8.12`, `ring 0.17.14`, `rustix 1.1.6`, `rustls 0.23.49`, `rustls-native-certs 0.8.5`, `rustls-pemfile 2.2.0`, `rustls-pki-types 1.16.0`, `rustls-webpki 0.103.17`, `schannel 0.1.31`, `security-framework 3.7.0`, `security-framework-sys 2.17.0`, `serde 1.0.230`, `serde_core 1.0.230`, `serde_derive 1.0.230`, `serde_json 1.0.157`, `sha1 0.10.7`, `sha2 0.10.9`, `signal-hook-registry 1.4.9`, `signature 2.2.0`, `simd-adler32 0.3.10`, `slab 0.4.12`, `smallvec 1.16.7`, `socket2 0.6.7`, `subtle 2.6.1`, `syn 2.0.119`, `syn 3.0.10`, `sysinfo 0.40.5`, `thiserror 2.0.21`, `thiserror-impl 2.0.21`, `tokio 1.55.0`, `tokio-macros 2.7.2`, `tokio-rustls 0.26.6`, `tokio-tungstenite 0.26.2`, `tungstenite 0.26.2`, `typenum 1.20.1`, `unicode-ident 1.0.27`, `universal-hash 0.5.1`, `untrusted 0.9.0`, `utf-8 0.7.6`, `webpki-roots 1.0.12`, `winapi 0.3.9`, `winapi-x86_64-pc-windows-gnu 0.4.0`, `windows 0.62.2`, `windows-collections 0.3.2`, `windows-core 0.62.2`, `windows-future 0.3.2`, `windows-implement 0.60.2`, `windows-interface 0.59.3`, `windows-link 0.101.0`, `windows-link 0.2.1`, `windows-numerics 0.3.1`, `windows-result 0.4.1`, `windows-strings 0.5.1`, `windows-sys 0.52.0`, `windows-sys 0.59.0`, `windows-sys 0.61.2`, `windows-targets 0.52.6`, `windows-threading 0.2.1`, `windows_aarch64_gnullvm 0.52.6`, `windows_x86_64_gnu 0.52.6`, `winreg 0.56.0`, `x25519-dalek 2.0.1`, `zerocopy 0.8.66`, `zeroize 1.9.2`, `zeroize_derive 1.5.0`, `zip 2.6.1`, `zlib-rs 0.6.10`, `zmij 1.0.23`, `zopfli 0.8.4`

## DLNE Donate

The same kind of libraries, 321 of them, 198 of which the `dlne` program does not have:

`ab_glyph 0.2.33`, `ab_glyph_rasterizer 0.1.10`, `ahash 0.8.17`, `arboard 3.7.0`, `arc-swap 1.9.5`, `arrayvec 0.7.9`, `as-raw-xcb-connection 1.0.1`, `ash 0.38.0+1.3.281`, `async-broadcast 0.7.2`, `async-recursion 1.2.0`, `async-trait 0.1.92`, `bit-set 0.8.0`, `bit-vec 0.8.0`, `bytemuck 1.25.2`, `bytemuck_derive 1.12.1`, `byteorder-lite 0.1.0`, `calloop 0.13.0`, `calloop 0.14.5`, `calloop-wayland-source 0.3.0`, `calloop-wayland-source 0.4.2`, `clipboard-win 5.5.0`, `codespan-reporting 0.11.1`, `crossbeam-channel 0.5.17`, `crossbeam-queue 0.3.14`, `crossbeam-utils 0.8.23`, `cursor-icon 1.2.0`, `displaydoc 0.2.7`, `dlib 0.5.3`, `document-features 0.2.12`, `downcast-rs 1.2.1`, `dpi 0.1.2`, `ecolor 0.31.1`, `eframe 0.31.1`, `egui 0.31.1`, `egui-wgpu 0.31.1`, `egui-winit 0.31.1`, `egui_glow 0.31.1`, `emath 0.31.1`, `endi 1.1.1`, `enumflags2 0.7.12`, `enumflags2_derive 0.7.12`, `epaint 0.31.1`, `epaint_default_fonts 0.31.1`, `error-code 3.4.0`, `event-listener 5.4.2`, `event-listener-strategy 0.5.4`, `fastrand 2.5.0`, `fdeflate 0.3.7`, `foldhash 0.1.5`, `form_urlencoded 1.2.3`, `futures-io 0.3.34`, `futures-lite 2.7.0`, `futures-macro 0.3.34`, `gethostname 1.1.0`, `glow 0.16.0`, `glutin 0.32.3`, `glutin-winit 0.5.0`, `glutin_egl_sys 0.7.1`, `glutin_glx_sys 0.6.1`, `glutin_wgl_sys 0.6.1`, `gpu-alloc 0.6.2`, `gpu-alloc-types 0.3.1`, `gpu-allocator 0.27.0`, `gpu-descriptor 0.3.2`, `gpu-descriptor-types 0.2.0`, `hashbrown 0.15.5`, `heck 0.5.0`, `hex 0.4.3`, `hexf-parse 0.2.1`, `icu_collections 2.4.0`, `icu_locale_core 2.4.0`, `icu_normalizer 2.4.0`, `icu_normalizer_data 2.4.0`, `icu_properties 2.4.0`, `icu_properties_data 2.4.0`, `icu_provider 2.4.0`, `idna 1.1.0`, `idna_adapter 1.2.2`, `image 0.25.10`, `keyboard-types 0.7.0`, `khronos-egl 6.0.0`, `ksni 0.3.9`, `libloading 0.8.9`, `linux-raw-sys 0.4.15`, `litemap 0.8.3`, `litrs 1.1.0`, `lock_api 0.4.14`, `memmap2 0.9.12`, `memoffset 0.9.1`, `miniz_oxide 0.8.9`, `moxcms 0.8.2`, `muda 0.15.3`, `naga 24.0.0`, `nohash-hasher 0.2.0`, `ordered-float 4.6.0`, `ordered-stream 0.2.1`, `owned_ttf_parser 0.25.3`, `parking 2.2.1`, `parking_lot 0.12.5`, `parking_lot_core 0.9.12`, `pastey 0.2.3`, `percent-encoding 2.3.2`, `png 0.18.1`, `polling 3.12.0`, `pollster 0.4.0`, `potential_utf 0.1.6`, `presser 0.3.1`, `proc-macro-crate 3.5.0`, `profiling 1.0.18`, `pxfm 0.2.2`, `quick-xml 0.41.0`, `range-alloc 0.1.5`, `raw-window-handle 0.6.2`, `renderdoc-sys 1.1.0`, `rustc-hash 1.1.0`, `rustc-hash 2.1.5`, `rustix 0.38.44`, `rustversion 1.0.23`, `scoped-tls 1.0.1`, `scopeguard 1.2.0`, `serde_repr 0.1.21`, `smithay-client-toolkit 0.19.2`, `smithay-client-toolkit 0.20.0`, `smithay-clipboard 0.7.3`, `smol_str 0.2.2`, `spirv 0.3.0+sdk-1.3.268.0`, `stable_deref_trait 1.2.1`, `static_assertions 1.1.0`, `strum 0.26.3`, `strum_macros 0.26.4`, `synstructure 0.14.0`, `termcolor 1.4.1`, `thiserror 1.0.69`, `thiserror-impl 1.0.69`, `tinystr 0.8.5`, `toml_datetime 1.1.3+spec-1.1.0`, `toml_edit 0.25.22+spec-1.1.0`, `toml_parser 1.1.7+spec-1.1.0`, `tracing 0.1.45`, `tracing-attributes 0.1.32`, `tracing-core 0.1.37`, `tray-icon 0.19.3`, `ttf-parser 0.25.1`, `type-map 0.5.1`, `unicode-segmentation 1.14.0`, `unicode-width 0.1.14`, `unicode-xid 0.2.6`, `url 2.5.9`, `utf8_iter 1.1.0`, `utf_types 1.0.0`, `uuid 1.29.3`, `wayland-backend 0.3.17`, `wayland-client 0.31.15`, `wayland-csd-frame 0.3.0`, `wayland-cursor 0.31.14`, `wayland-protocols 0.32.13`, `wayland-protocols-experimental 20250721.0.1`, `wayland-protocols-misc 0.3.12`, `wayland-protocols-plasma 0.3.12`, `wayland-protocols-wlr 0.3.12`, `wayland-scanner 0.31.11`, `wayland-sys 0.31.11`, `web-time 1.1.0`, `webbrowser 1.2.8`, `wgpu 24.0.5`, `wgpu-core 24.0.5`, `wgpu-hal 24.0.4`, `wgpu-types 24.0.0`, `winapi-util 0.1.11`, `windows 0.58.0`, `windows-core 0.58.0`, `windows-implement 0.58.0`, `windows-interface 0.58.0`, `windows-result 0.2.0`, `windows-strings 0.1.0`, `winit 0.30.13`, `winnow 1.0.5`, `writeable 0.6.4`, `x11-dl 2.21.0`, `x11rb 0.13.2`, `x11rb-protocol 0.13.2`, `xcursor 0.3.12`, `xkbcommon-dl 0.4.2`, `xkeysym 0.2.1`, `yoke 0.8.4`, `yoke-derive 0.8.4`, `zbus 5.19.0`, `zbus_macros 5.19.0`, `zbus_names 4.3.5`, `zcheapstr 1.4.0`, `zerofrom 0.1.8`, `zerofrom-derive 0.1.8`, `zerotrie 0.2.5`, `zerovec 0.11.9`, `zerovec-derive 0.11.7`, `zvariant 5.15.1`, `zvariant_derive 5.15.1`, `zvariant_utils 4.2.0`

It carries the fonts **Ubuntu Light** (Ubuntu Font Licence), **Noto Emoji** (SIL Open Font Licence), **Hack** and **emoji-icon-font** (MIT and
Bitstream Vera).

### The start of the Linux AppImage

The `.AppImage` begins with AppImage's own start program, [type2-runtime](https://github.com/AppImage/type2-runtime/tree/20251108), release
20251108, unchanged (MIT). Inside it, linked in: **libfuse 3.15.0 (GNU LGPL 2.1)**, squashfuse 0.5.2, Zstandard, zlib, mimalloc and musl.

**Your right to the source of libfuse:** the exact version is [fuse-3.15.0](https://github.com/libfuse/libfuse/releases/tag/fuse-3.15.0), and
the change made to it and the build scripts are in type2-runtime at the tag above. You may change libfuse, build the start program again
and put it in front of the rest of the AppImage.

## DLNE Code Assistant (the editor extension)

No libraries of others are packed into it.

## DLNE Chat (the Android app)

Libraries under the Apache Licence 2.0: AndroidX Core 1.17.0, ExifInterface 1.4.2, Activity Compose 1.11.0, Lifecycle 2.9.4, Jetpack
Compose (BOM 2025.10.01) with Material 3, Kotlin 2.2.21 with its coroutines 1.10.2 and serialization 1.9.0, and OkHttp 4.12.0 with Okio.
OkHttp carries the **Public Suffix List** (<https://publicsuffix.org>), licensed **Mozilla Public License 2.0**; its source is that site.

## The engines a coordinator hands to the computers that help

These are not in the downloads here. A DLNE server gives them to its workers.

| What | Licence |
|---|---|
| [llama.cpp](https://github.com/ggml-org/llama.cpp) b13623, with ggml and the parts it brings (cpp-httplib, nlohmann/json, miniaudio, wuffs, subprocess.h, shaderc) | MIT and others, see the texts |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) v1.9.5 (speech) | MIT. Built with the GNU C++ libraries linked in (GPL 3 with the GCC runtime exception) |
| [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) master-1017-be48649 (pictures), with libwebp and libwebm | MIT and BSD |
| Windows: Microsoft Visual C++ runtime 14.52 | Microsoft Software License Terms (redistributable files) |
| Windows: LLVM OpenMP (`libomp.dll`) | Apache 2.0 with LLVM exception |
| NVIDIA cards: the CUDA runtime libraries (`cudart`, `cublas`) | [NVIDIA CUDA Toolkit EULA](https://docs.nvidia.com/cuda/eula/) |

The models DLNE downloads are made by others and are not part of DLNE. Each has its own licence, on the page it is downloaded from.
