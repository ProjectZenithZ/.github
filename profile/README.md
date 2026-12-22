# Project Zenith

**Project Zenith** is the home of **Z** (`.z`) — a statically typed, immutable-by-default compiled language and pure-Z native game, GPU rendering, and declarative UI stack built for deterministic simulation, high-performance graphics, and modern UI.

## Architecture

```mermaid
flowchart TD
    zlang["zlang\nCompiler • Core IR • VM • Native ABI v2 & Exe • ZSON • CLI"]
    zstd["zstd (z:zstd)\nStandard Library • Math • Zero-Copy Buffers"]
    zson["zson (z:zson)\nZSON Evaluator & Pure-Z JSON Codec"]
    zcodec["zcodec (z:zcodec)\nURL Query • Forms • HTTP Headers"]
    znet["znet (z:znet)\nTCP • UDP • DNS • WASM WebSocket"]
    ztls["ztls (z:ztls)\nTLS 1.3/1.2 (rustls + Mozilla Roots)"]
    zhttp["zhttp (z:zhttp)\nAxios-Style HTTP/1.1 & WASM fetch()"]
    ztest["ztest (z:ztest)\nTesting Framework"]
    zplatform["zplatform (z:zplatform)\nHost Capabilities"]
    zwgpu["zwgpu (z:zwgpu)\nPure-Z WebGPU / wgpu-native FFI"]
    zwgsl["zwgsl (z:zwgsl)\nZ-to-WGSL Shader Compiler Plugin"]
    zwindow["zwindow (z:zwindow)\nCross-Platform Window, Gestures & WebView HUD"]
    zrender["zrender (z:zrender)\nPure-Z 3D Renderer & Procedural Meshes"]
    zengine["zengine (z:zengine)\nECS • Physics • SaveStore & Native Runners"]
    zreact["zreact (z:zreact)\nReact-Style JSX UI, Hooks & Reconciler"]
    zjetbrains["zjetbrains\nIntelliJ / JetBrains IDE Plugin"]
    zbench["zbench\nCross-Language Benchmark Suite"]
    zorg["zorg\nMulti-Agent & Jira Coordination Skill"]
    app["Games & Applications (e.g. Hearthside)"]

    zlang --> zstd
    zlang --> zson
    zlang --> ztest
    zlang --> zplatform
    zlang --> zwgsl
    zlang -.-> zjetbrains
    zlang -.-> zbench

    zstd --> zwgpu
    zstd --> zwindow
    zstd --> zengine
    zplatform --> zengine
    zwindow --> zrender
    zwgpu --> zrender
    zwgsl --> zrender
    zengine --> zrender

    zstd --> zcodec
    zstd --> znet
    znet --> ztls
    zson --> zhttp
    zcodec --> zhttp
    znet --> zhttp
    ztls --> zhttp
    zhttp --> app
    zrender --> app
    zengine --> app
    zreact --> app
```

## Repositories

### Language & Core Packages
| Repository | Package | Description |
| --- | --- | --- |
| [**zlang**](https://github.com/ProjectZenithZ/zlang) | `z` CLI | Lexer, parser (importable hygienic `control` constructs & `loop`, interface inheritance `interface Child : Parent`, collection `if`/`for` builders, array/struct/variadic `...` spread + `without`, `import [dynamic] data` + `import data table` with content-addressed sub-value interning, **ZSON** `.zson` data language + `z zson` / `z eval`, `with context(mut T)`, `@platform(...)`, library-agnostic JSX, `compose` methods, `is`/`!is` type tests, `.module.css`/`.json` asset loaders), typechecker, Core IR, flow-narrowing VM, Native ABI v2 C99 backend (`hs2_cow` refcount Copy-on-Write, standalone `--exe` / `--release` / `--tree-shake` / `--wasm --wasm-html` builds, native AOT `Json.parse<T>` / `Json.stringify`, `@library` / `c:<lib>:<symbol>` C FFI, `@NoHeap`/`@FixedLayout`, `compilerPlugins`), parallel `z lint` / `z lint --fix` + `z format` (34 documented rules), and package manager. |
| [**zstd**](https://github.com/ProjectZenithZ/zstd) | `z:zstd` | Core standard library: `std.control` (`unless ... else`, `when`, `repeat`, `until`), `std.math` (`@NoHeap @FixedLayout` `Vec2`, `Vec2i`, `Vec3`, `Vec4`, `Mat4`), `std.buffers` (`ByteBuffer`, `Float32Buffer`, `Uint32Buffer` with zero-copy FFI pointers), `std.collections` (`Map`, `Set`, `Iterable<T>`), `std.json` (`RawJson`, `JsonAssetLoader`), `std.string`, and `std.prelude` (`Releasable`, `Closeable`). |
| [**zson**](https://github.com/ProjectZenithZ/zson) | `z:zson` | Runtime ZSON evaluator (`evalFile`, `evalSource`) for `import dynamic data` on `.zson` files, plus pure-Z JSON codec (`zson.json`: `JsonValue`, `Json.parseValue`, `Json.encodeValue`, `Json.escapeString`, `JsonResult<T>`). |
| [**ztest**](https://github.com/ProjectZenithZ/ztest) | `z:ztest` | `@Test` discovery, `Assert` assertions, and isolated VM test runner (used via `devDependencies`). |
| [**zplatform**](https://github.com/ProjectZenithZ/zplatform) | `z:zplatform` | Cross-platform host capability abstractions (clock, filesystem, storage) for macOS, Windows, Linux, Android, and Web/WASM. |

### Networking & Wire Codecs
| Repository | Package | Description |
| --- | --- | --- |
| [**zcodec**](https://github.com/ProjectZenithZ/zcodec) | `z:zcodec` | Pure-Z encoding & wire-format toolkit (`macos`, `linux`, `windows`, `android`, `wasm`): RFC 3986 `Query` percent-encode/decode, `Form` (`urlencoded` & `multipart/form-data`), and case-insensitive HTTP `Headers` (`toWireString` / `parseWire`). |
| [**znet**](https://github.com/ProjectZenithZ/znet) | `z:znet` | Cross-platform transport layer: zero-dependency native TCP (`TcpStream`, `TcpListener`), UDP (`UdpSocket`), and DNS (`Dns.resolve`) for macOS/Linux/Windows/Android, plus auto-bundled Emscripten `EM_JS` `WebSocket` (`znet.ws`) for WASM. |
| [**ztls**](https://github.com/ProjectZenithZ/ztls) | `z:ztls` | TLS 1.3 / 1.2 client stream (`TlsStream`) powered by `rustls` + bundled Mozilla root CAs (`webpki-roots`) for uniform HTTPS across macOS, Linux, Windows, and Android. |
| [**zhttp**](https://github.com/ProjectZenithZ/zhttp) | `z:zhttp` | Axios-style HTTP/1.1 client (`HttpClient`, `Url.parse`, `HttpWire`, `get`/`post`/`put`/`patch`/`delete`/`getJson`/`postJson`) over `znet` + `ztls` on native/Android and auto-bundled Emscripten `EM_JS` `fetch()` on WASM. |

### GPU, Rendering, Engine & UI
| Repository | Package | Description |
| --- | --- | --- |
| [**zwgpu**](https://github.com/ProjectZenithZ/zwgpu) | `z:zwgpu` | Pure-Z FFI bindings to `wgpu-native` v29 (`webgpu.h` C ABI): opaque handles, usage/format enums, ergonomic `GpuDevice`/`GpuQueue`/`GpuBuffer`/`GpuRenderPipeline` wrappers, macOS `CAMetalLayer` surface attachment, `Releasable`/`Closeable` GPU resource lifecycle, and RGBA readback. |
| [**zwgsl**](https://github.com/ProjectZenithZ/zwgsl) | `z:zwgsl` | Standalone WGSL shader compiler plugin (`zwgsl-emit`) and annotation package (`@EmitWgsl`, `@Shader`, `@ShaderEntry`, `@Vertex`, `@Fragment`, `ShaderRef<T>`, `Texture2D`, `DepthTexture`, `Sampler`) that compiles Z-authored shaders to `.wgsl` and `manifest.json` during `z build`. |
| [**zwindow**](https://github.com/ProjectZenithZ/zwindow) | `z:zwindow` | Cross-platform native windowing (`macos`, `wasm`, `android`): `ZWindow`, trackpad/touch gestures (`scrollX`, `scrollY`, `magnify`, `rotate`), `WKWebView` HUD overlay, macOS menu bar, and desktop/live wallpaper mode. |
| [**zrender**](https://github.com/ProjectZenithZ/zrender) | `z:zrender` | 100% pure-Z 3D rendering package built on `zwgpu` and `zwgsl`: `ZRenderer`, `GpuMesh`, headless & macOS `CAMetalLayer` / Android Vulkan rendering, typed `ShaderRef<T>` pipeline caching, shadow passes, instanced world draws, pixel-art post-processing, ZMSH decoder, and procedural terrain/mesh builders. |
| [**zengine**](https://github.com/ProjectZenithZ/zengine) | `z:zengine` | ECS `World` & `ComponentStore<T>` bindings, Rust physics (`z-physics`), pure-Z `engine.storage.SaveStore`, macOS & Android (`arm64-v8a` APK + `VillageWallpaperService` live wallpaper) native hosts, `@GameEntry` runner discovery, and live hot-reloading runners. |
| [**zreact**](https://github.com/ProjectZenithZ/zreact) | `z:zreact` | Declarative React-style UI library in Z: `VNode`, `jsx` / `jsxFragment`, `createPortal`, hooks (`useState`, `useReducer`, `useEffect`, `useMemo`, `useCallback`, `useRef`, `useContext`, `EffectQueue`), `ZReact.mount`/`update`, effectful `EventHandler` & `EventBinder`, pure-Z `.module.css` `CssModuleLoader` asset loader, recursive keyed `Reconciler.diff`, and WebView DOM host bridge. |

### Developer, Benchmarking & Agent Tooling
| Repository | Description |
| --- | --- |
| [**zjetbrains**](https://github.com/ProjectZenithZ/zjetbrains) | Official IntelliJ / JetBrains IDE plugin for `.z` and `.zson` — syntax & JSX highlighting, `control` auto-import & PSI support, `ZSON Preview` tool window with live parameter inputs, `compose` & `is`/`!is` support, Variable Usage Flow Tree overlay, Trace in Z gutter action & tool window, collapsible `compose` & enum default ghost inlays, `compilerPlugins` & annotation completions, `z check` / `z lint` annotator, navigation, and architecture graph (installable via `z ide install`). |
| [**zbench**](https://github.com/ProjectZenithZ/zbench) | Shared cross-language benchmark framework comparing C (`-O3`), Rust (`-O`), Java, Z-Native (`--native` lib & `--exe`), and Z-Interp with output checksum verification, startup/p50/p95/RSS reporting, and automated `README.md` benchmark tables. |
| [**zorg**](https://github.com/ProjectZenithZ/zorg) | Multi-agent coordination skill (`SKILL.md`), workflow rules, and Jira CLI helpers for Project Zenith. |

## How Everything Connects

1. **Author in `.z` + `.module.css`:** Write deterministic simulation logic, `@Shader` WGSL shaders (`zwgsl`), and JSX UI components (`zreact`) in `.z` with scoped `.module.css` stylesheets (`z generate` emits typed `.z` CSS structs and `out/styles.css`).
2. **Manage dependencies cleanly:** Packages declare versioned namespaced dependencies (`"z:zstd"`, `"z:zwgpu"`, `"z:zwgsl"`, `"z:zrender"`, `"z:zengine"`, `"z:zreact"`) cached in `~/.zenith/.cache/`, with optional gitignored `z-local.json` overrides for sibling local development.
3. **Compile to Native ABI v2 or Standalone Executables:** `z build z-package.json --out out/app --native` compiles Z to a native shared library with live hot-reloading (`F6`) inside `zengine`'s runner, while `--exe` (and `--release` for `-O2`) builds standalone native executables and triggers configured `compilerPlugins` (such as `zwgsl-emit`).

See the full [**Z Language Reference**](https://github.com/ProjectZenithZ/zlang/blob/main/docs/LANGUAGE_REFERENCE.md) to get started.
