# Project Zenith

**Project Zenith** is the home of **Z** (`.z`) — a statically typed, immutable-by-default compiled language and native game/UI stack built for deterministic simulation, high-performance rendering, and modern declarative UI.

## Architecture

```mermaid
flowchart TD
    zlang["zlang\nCompiler • Core IR • VM • Native ABI v2 • CLI"]
    zstd["zstd (z:zstd)\nStandard Library"]
    ztest["ztest (z:ztest)\nTesting Framework"]
    zplatform["zplatform (z:zplatform)\nHost Capabilities"]
    zrender["zrender (z:zrender)\nwgpu 3D Renderer & Procedural Models"]
    zengine["zengine (z:zengine)\nECS • Physics • Native Runners & wry Overlay"]
    zreact["zreact (z:zreact)\nReact-Style JSX UI, Hooks & Reconciler"]
    zjetbrains["zjetbrains\nIntelliJ / JetBrains IDE Plugin"]
    zorg["zorg\nMulti-Agent & Jira Coordination Skill"]
    app["Games & Applications (e.g. Hearthside)"]

    zlang --> zstd
    zlang --> ztest
    zlang --> zplatform
    zlang -.-> zjetbrains

    zstd --> zengine
    zplatform --> zengine
    zrender --> zengine
    zengine --> app
    zreact --> app
```

## Repositories

### Language & Core Packages
| Repository | Package | Description |
| --- | --- | --- |
| [**zlang**](https://github.com/ProjectZenithZ/zlang) | `z` CLI | Lexer, parser (with library-agnostic JSX & `.module.css`/`.json` imports), typechecker, Core IR, flow-narrowing VM, Native ABI v2 C99 backend (`hs2_cow` refcount Copy-on-Write), linter, and package manager. |
| [**zstd**](https://github.com/ProjectZenithZ/zstd) | `z:zstd` | Core standard library (`std.math`, `std.collections`, `std.string`). |
| [**ztest**](https://github.com/ProjectZenithZ/ztest) | `z:ztest` | `@Test` discovery, assertions, and isolated VM test runner (used via `devDependencies`). |
| [**zplatform**](https://github.com/ProjectZenithZ/zplatform) | `z:zplatform` | Cross-platform host capability abstractions (clock, filesystem, storage) for macOS, Windows, Linux, Android, and Web/WASM. |

### Engine, Rendering & UI
| Repository | Package | Description |
| --- | --- | --- |
| [**zrender**](https://github.com/ProjectZenithZ/zrender) | `z:zrender` | Rust + `wgpu` Scene v1 3D renderer, procedural JSON `model.json` compiler with canonical parameter deduplication, terrain/water exporter, and Z visual bindings. |
| [**zengine**](https://github.com/ProjectZenithZ/zengine) | `z:zengine` | ECS `World` & `ComponentStore<T>` bindings, Rust physics (`z-physics`), live hot-reloading native runners, and cross-platform transparent `wry` WebView UI overlay (`WKWebView` / `WebView2` / `WebKitGTK`). |
| [**zreact**](https://github.com/ProjectZenithZ/zreact) | `z:zreact` | Declarative React-style UI library in Z: `VNode`, `jsx` / `jsxFragment`, `createPortal`, hooks (`useState`, `useReducer`, `useEffect`, `useMemo`, `useCallback`, `useRef`, `useContext`, `EffectQueue`), recursive keyed `Reconciler.diff`, and WebView DOM host bridge. |

### Developer & Agent Tooling
| Repository | Description |
| --- | --- |
| [**zjetbrains**](https://github.com/ProjectZenithZ/zjetbrains) | Official IntelliJ / JetBrains IDE plugin for `.z` — syntax & JSX tag highlighting, `z check` / `z lint` annotator, completion, navigation, and architecture graph (installable via `z ide install`). |
| [**zorg**](https://github.com/ProjectZenithZ/zorg) | Multi-agent coordination skill (`SKILL.md`), workflow rules, and Jira CLI helpers for Project Zenith. |

## How Everything Connects

1. **Author in `.z` + `.module.css`:** Write deterministic simulation logic and JSX UI components in `.z` with scoped `.module.css` stylesheets (`z generate` emits typed `.z` CSS structs and `out/styles.css`).
2. **Manage dependencies cleanly:** Packages declare versioned namespaced dependencies (`"z:zstd"`, `"z:zrender"`, `"z:zengine"`, `"z:zreact"`) cached in `~/.zenith/.cache/`, with optional gitignored `z-local.json` overrides for sibling local development.
3. **Compile to Native ABI v2:** `z build z-package.json --out out/app --native` compiles Z directly to a native shared library with live hot-reloading (`F6`) inside `zengine`'s runner.

See the full [**Z Language Reference**](https://github.com/ProjectZenithZ/zlang/blob/main/docs/LANGUAGE_REFERENCE.md) to get started.
