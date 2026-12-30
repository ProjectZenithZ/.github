# Project Zenith

**Project Zenith** is the home of **Z** (`.z`) — a statically typed, immutable-by-default compiled language and pure-Z native ecosystem for **ML/deep learning, audio DSP, GPU rendering, declarative web/native UI, and deterministic simulation**.

## Architecture

```mermaid
flowchart TD
    subgraph Core["Language & Core"]
        zlang["zlang\nCompiler • Core IR • VM • Native ABI v2 (macOS/Linux/Win/WASM) • Linter"]
        zstd["zstd\nStandard Library • Math • Zero-Copy Buffers"]
        zson["zson\nZSON Evaluator & JSON Codec"]
        zcommand["zcommand\nCLI Flags, Subcommands & Help"]
        ztest["ztest\nTesting Framework"]
        zplatform["zplatform\nHost Capabilities"]
    end

    subgraph GPU["GPU & Compute Backends"]
        zwgpu["zwgpu\nWebGPU / Metal / Vulkan / DX12 FFI + Buffer Pool"]
        zwgsl["zwgsl\nZ-to-WGSL Shader Compiler Plugin"]
        zcuda["zcuda\nCUDA 12.6 + cuBLAS Tensor Core Backend (sm_86)"]
    end

    subgraph ML["ML, Deep Learning & Audio"]
        ztensor["ztensor\nUnified CPU/GPU Tensor • 50+ FP32/FP16 WGSL Kernels"]
        zsafetensor["zsafetensor\nStandalone .safetensors Codec & Streaming Writer"]
        ztorch["ztorch\nPure-Z DAG Autograd • nn • AdamW • GGUF • cpu/cuda/wgpu Backends"]
        zonnx["zonnx\nPure-Z ONNX Runtime & Graph Executor"]
        zfft["zfft\nPure-Z & GPU STFT / iSTFT"]
        zaudio["zaudio\nNative & Web Audio I/O • WAV/MP3"]
    end

    subgraph UI["Engine, Rendering, Native UI & Web"]
        zwindow["zwindow\nCross-Platform Window & WebView"]
        zrender["zrender\nPure-Z 3D Renderer & Procedural Meshes"]
        zengine["zengine\nECS • Physics • SaveStore & Runners"]
        zreact["zreact\nJSX Runtime, Hooks & Reconciler"]
        zweb["zweb\nWASM DOM Host, Web Workers & Cache"]
        zcss["zcss\nScoped CSS Modules"]
        zlayout["zlayout\nCSS Flexbox/Grid/Block Layout Engine"]
        zfont["zfont\nOpenType/TTF Font Shaper & Glyph Atlas"]
        zsvg["zsvg\nSVG Parser & 4x4 RGBA Rasterizer"]
        zui["zui\nRetained UI Tree, A11y & Draw-List Painter"]
        zui_gpu["zui-gpu\nGPU UI Renderer (zwgpu + WGSL)"]
    end

    subgraph Net["Networking, Web Backend & Security"]
        zcodec["zcodec\nURL • Forms • Headers"]
        znet["znet\nTCP • UDP • DNS • WS"]
        ztls["ztls\nTLS 1.3 (rustls)"]
        zcrypto["zcrypto\nCrypto & HS256 JWT (ring)"]
        zhttp["zhttp\nHTTP/1.1 & fetch()"]
        zsummer["zsummer\nSpring-Inspired Web & App Framework"]
        zswagger["zswagger\nOpenAPI 3.0.3 & Swagger UI"]
    end

    subgraph Apps["Applications & Models"]
        zemucs["zemucs & zemucs_web (Layer)\nHTDemucs v4 Stem Separation (Native & Browser)"]
        zmrt3["zmrt3\nMagenta RT 3 (T25 / T35 Dual-Pyramid) in Z"]
        zexample["zexample\nReference zsummer Web App"]
        games["Games & Apps (e.g. Hearthside)"]
    end

    zlang --> zstd
    zlang --> zson
    zlang --> ztest
    zlang --> zwgsl
    zstd --> zcommand
    zstd --> zwgpu
    zstd --> zcuda
    zstd --> zfft
    zstd --> zaudio

    zwgpu --> ztensor
    zwgsl --> ztensor
    ztensor --> zsafetensor
    zsafetensor --> ztorch
    ztensor --> ztorch
    zwgpu --> ztorch
    zwgsl --> ztorch
    zcuda -.-> ztorch
    ztensor --> zonnx

    zonnx --> zemucs
    zfft --> zemucs
    zaudio --> zemucs
    zreact --> zemucs
    zweb --> zemucs

    ztorch --> zmrt3
    zcommand --> zmrt3
    zcuda -.-> zmrt3

    zwgpu --> zrender
    zwgsl --> zrender
    zwindow --> zrender
    zengine --> zrender
    zrender --> games
    zreact --> games
    zweb --> games
    zcss --> zreact
    zreact --> zui
    zcss --> zui
    zlayout --> zui
    zfont --> zui
    zsvg --> zui
    zui --> zui_gpu
    zwgpu --> zui_gpu
    zui_gpu --> games
    znet --> ztls --> zhttp --> games
    zcodec --> zhttp
    zson --> zhttp
    zhttp --> zsummer
    zcrypto --> zsummer
    zswagger --> zsummer
    zsummer --> zexample
```

## Repositories

### Language & Core Packages
| Repository | Package | Description |
| --- | --- | --- |
| [**zlang**](https://github.com/ProjectZenithZ/zlang) | `z` CLI | Lexer, parser (hygienic `control` constructs, `infix` operators, implicit `this.`, compile-time field unrolling `collectFields`/`mapFields`/`mapFieldsWithPath`, `jsxRuntime`, `style={{ ... }}`, `className={[...]}`, ZSON, `.module.css`/`.json` asset loaders), typechecker, Core IR, VM (`z test` + `z.reflect`), Native ABI v2 C99 backend (`hs2_cow` Copy-on-Write, `--exe`/`--release`/`--wasm`, macOS/Linux/Windows `z.exe`), `compilerPlugins`, and `z lint` / `z lint --fix` (including `no-unnecessary-this`, `no-unnecessary-jsx-parens`, `wrap-imports`). |
| [**zstd**](https://github.com/ProjectZenithZ/zstd) | `z:zstd` | Core standard library: `std.control`, `std.math` (`Vec2`/`Vec3`/`Vec4`/`Mat4`), `std.buffers` (`ByteBuffer`, `Float32Buffer`, `Uint32Buffer`), `std.collections` (`Map`, `Set`), `std.fs`, `std.json`, `std.strings`, and `std.prelude`. |
| [**zcommand**](https://github.com/ProjectZenithZ/zcommand) | `z:zcommand` | Pure-Z CLI & argument parser: typed flags (`string`, `int`, `float`, `bool`, short flags, `--flag=value`), subcommands, required-flag validation, and auto-generated `--help`. |
| [**zson**](https://github.com/ProjectZenithZ/zson) | `z:zson` | Runtime ZSON evaluator (`evalFile`, `evalSource`) and pure-Z JSON codec (`JsonValue`, `Json.parseValue`, `Json.encodeValue`). |
| [**ztest**](https://github.com/ProjectZenithZ/ztest) | `z:ztest` | `@Test` discovery, assertions (`assertEq`, `assertApproxEq`, `assertTrue`), and isolated VM test runner. |
| [**zplatform**](https://github.com/ProjectZenithZ/zplatform) | `z:zplatform` | Cross-platform host capability abstractions (archived). |

### ML, Deep Learning & Audio
| Repository | Package | Description |
| --- | --- | --- |
| [**ztensor**](https://github.com/ProjectZenithZ/ztensor) | `z:ztensor` | Unified CPU/WebGPU/CUDA `Tensor` (native `Int[]` shapes, `Device`, `DType`, CPU math ops) and 50+ FP32/FP16 WGSL compute shaders (`matmul`, `conv1d`/`conv2d`, `convTranspose`, `groupNorm`, `layerNorm`, `gelu`, `softmax`, fused `Conv+GLU`). |
| [**zsafetensor**](https://github.com/ProjectZenithZ/zsafetensor) | `z:zsafetensor` | Standalone HuggingFace `.safetensors` binary serializer/deserializer (F32/F16, arbitrary-rank `Int[]` shapes, and zero-copy streaming `writeSafeTensorsFile`) depending only on `std` and `ztensor`. |
| [**ztorch**](https://github.com/ProjectZenithZ/ztorch) | `z:ztorch` | Pure-Z deep learning framework layered on `ztensor` and `zsafetensor`: zero-`Tape` DAG autograd, scalar & tensor operators, multi-axis slicing (`t[r, c]`, `t[:, a:b]`), `Tensor.cat`, `@Functional` `Module` + `nn` (`Linear`, `Embedding`, `LayerNorm`, `RMSNorm`, `GRUCell`, `ResBlock`), grouped `AdamW` + schedulers, GGUF I/O, and modular `backends/` (`cpu`, `cuda`, `wgpu` with 17 WGSL shaders). |
| [**zcuda**](https://github.com/ProjectZenithZ/zcuda) | `z:zcuda` | CUDA 12.6 + cuBLAS (`sm_86` TF32 & BF16 Tensor Cores) native backend with 64 MB zero-churn step scratch arena, CUDA Graph capture/replay, pre-bound cuBLAS workspace, and fused GPU `embedding`, `layerNorm`, `gruGates`, `softcap`, `batchedGemm`, `crossEntropy`, `AdamW`, `GELU`, `SiLU`, and `Softmax` kernels. |
| [**zonnx**](https://github.com/ProjectZenithZ/zonnx) | `z:zonnx` | Pure-Z ONNX graph executor with runtime GPU buffer lifetime tracking, in-place ops, and FP16 fusion. |
| [**zfft**](https://github.com/ProjectZenithZ/zfft) | `z:zfft` | Pure-Z & GPU FFT/iFFT and STFT/iSTFT signal processing. |
| [**zaudio**](https://github.com/ProjectZenithZ/zaudio) | `z:zaudio` | Cross-platform audio I/O (native WAV/MP3 + browser Web Audio API with sample-aligned playback and atomic worker buffers). |

### GPU, Rendering, Engine & Web UI
| Repository | Package | Description |
| --- | --- | --- |
| [**zwgpu**](https://github.com/ProjectZenithZ/zwgpu) | `z:zwgpu` | Pure-Z FFI bindings to `wgpu-native` v29 (Metal/Vulkan/DX12/WebGPU) with 2-generation deferred buffer destroy ring, 256 MB VRAM pool, batched dispatch, and double-buffered queue pacing. |
| [**zwgsl**](https://github.com/ProjectZenithZ/zwgsl) | `z:zwgsl` | Standalone Z-to-WGSL shader compiler plugin (`zwgsl-emit`) for `@EmitWgsl`, `@Compute`, `@Vertex`, `@Fragment`, and `@FusableKernel`. |
| [**zwindow**](https://github.com/ProjectZenithZ/zwindow) | `z:zwindow` | Cross-platform native windowing (`macos`, `wasm`, `android`), gestures, and `WKWebView` HUD overlay. |
| [**zrender**](https://github.com/ProjectZenithZ/zrender) | `z:zrender` | 100% pure-Z 3D renderer built on `zwgpu` and `zwgsl`. |
| [**zengine**](https://github.com/ProjectZenithZ/zengine) | `z:zengine` | ECS `World`, Rust physics, `SaveStore`, and macOS/Android hot-reloading runners. |
| [**zreact**](https://github.com/ProjectZenithZ/zreact) | `z:zreact` | React-style JSX runtime (`jsxRuntime: "zreact"`), hooks, keyed reconciler, `style={{ ... }}`, and `className={[...]}`. |
| [**zweb**](https://github.com/ProjectZenithZ/zweb) | `z:zweb` | WASM DOM host bridge, Web Workers, `WebCache`, and `<title>` hoisting. |
| [**zcss**](https://github.com/ProjectZenithZ/zcss) | `z:zcss` | Scoped `.module.css` compiler plugin emitting typed `.z` structs and bundled `out/styles.css`. |
| [**zlayout**](https://github.com/ProjectZenithZ/zlayout) | `z:zlayout` | Pure-Z CSS layout engine (Flexbox, CSS Grid, Block/Inline, Tables, Multi-column, Sticky, RTL). |
| [**zfont**](https://github.com/ProjectZenithZ/zfont) | `z:zfont` | Pure-Z OpenType/TrueType/CFF font parser, variable font engine, shaper, color emoji renderer, and subpixel glyph atlas. |
| [**zsvg**](https://github.com/ProjectZenithZ/zsvg) | `z:zsvg` | Pure-Z SVG parser and 4×4 supersampled RGBA rasterizer. |
| [**zui**](https://github.com/ProjectZenithZ/zui) | `z:zui` | GPU-agnostic retained UI tree, event dispatcher, native form controls, accessibility tree, and `UiDrawList` painter bridging `zreact`, `zcss`, `zfont`, and `zlayout`. |
| [**zui-gpu**](https://github.com/ProjectZenithZ/zui-gpu) | `z:zui-gpu` | Pure-Z GPU UI renderer (`zwgpu` backend, Z-to-WGSL shaders, PNG decoder, and `UiOverlayState`). |

### Networking, Web Backend & Applications
| Repository | Description |
| --- | --- |
| [**zcodec**](https://github.com/ProjectZenithZ/zcodec) / [**znet**](https://github.com/ProjectZenithZ/znet) / [**ztls**](https://github.com/ProjectZenithZ/ztls) / [**zhttp**](https://github.com/ProjectZenithZ/zhttp) | Pure-Z URL/Form/Headers codecs, TCP/UDP/DNS/WebSocket transport, `rustls` TLS 1.3, and Axios-style HTTP/1.1 + WASM `fetch()`. |
| [**zcrypto**](https://github.com/ProjectZenithZ/zcrypto) | Cryptographic primitives and HS256 JWT signing/verification backed by `ring` (`libz_crypto`). |
| [**zsummer**](https://github.com/ProjectZenithZ/zsummer) / [**zswagger**](https://github.com/ProjectZenithZ/zswagger) / [**zexample**](https://github.com/ProjectZenithZ/zexample) | Spring-inspired zero-boilerplate Z web/app framework (`zsummer`), OpenAPI 3.0.3 + Swagger UI generator (`zswagger`), and reference web app (`zexample`). |
| [**zemucs**](https://github.com/ProjectZenithZ/zemucs) & [**zemucs_web**](https://github.com/ProjectZenithZ/zemucs_web) | Native & browser (Layer) HTDemucs v4 4-stem audio separation in pure Z + WebGPU (`1.18 s` warm wall time on Apple Silicon). |
| [**zmrt3**](https://github.com/ProjectZenithZ/zmrt3) | Magenta RT 3 (`T25Mem3`, `T35` Dual-Pyramid, `Mrt3Base` frozen GGUF transformer, `StemLoader`, `TrainT35`, `zcommand` CLI) built on `ztorch`. |
| [**zjetbrains**](https://github.com/ProjectZenithZ/zjetbrains) / [**zbench**](https://github.com/ProjectZenithZ/zbench) / [**zorg**](https://github.com/ProjectZenithZ/zorg) | Official JetBrains IDE plugin, cross-language benchmark suite, and multi-agent coordination skill. |

See the full [**Z Language Reference**](https://github.com/ProjectZenithZ/zlang/blob/main/docs/LANGUAGE_REFERENCE.md) to get started.
