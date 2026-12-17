---
sidebar_position: 2
---

# Packages

Packages published through the **LogicCuteGuy VPM Listing**, plus packages installed directly from GitHub.

**Listing URL**: [`https://vpm.logiccuteguy.com/index.json`](https://vpm.logiccuteguy.com/index.json)

| Package ID | Display Name | Latest | Unity | Description |
|---|---|---|---|---|
| `com.logiccuteguy.helptools` | LogicCuteGuy Help Tools | `1.0.1` | 2022.3.22f1 | 15+ editor utilities for scene management, object manipulation, and optimization |
| `com.logiccuteguy.lcgudonsharp` | LCGUdonSharp | `0.5.0` | 2022.3 | Adds interfaces, async/await, try/catch, collections/JSON and extended C# to the SDK's UdonSharp through compiler hooks |
| `com.logiccuteguy.digholeit` | DigHoleIt | `0.7.2` | 2022.3 | Diggable voxel zones for Unity Terrain, with synced runtime edits, foliage, packaged examples and seamless terrain-hole edges |
| `com.logiccuteguy.blendproperty` | Blend Property | `0.3.1` | 2022.3+ | Mesh modifier stacks and GPU physics for Unity, with shared VRChat/native standalone components |
| `com.logiccuteguy.wasm2hlsl` | WASM2HLSL for UdonSharp | `0.2.5` | 2022.3 | Runs `.wasm` WebAssembly kernels on the GPU as HLSL shaders, executed per pixel from UdonSharp with async GPU readback |
| `com.logiccuteguy.uihud` | UIHUD | `0.2.0` | 2022.3 | HUD + slide-in menus and UI widgets for VRChat worlds and standalone Unity games, on VR, desktop and mobile |
| `com.logiccuteguy.lcglocalization` | LCG Localization | `0.1.0` | 2022.3 | Text and asset localization for UdonSharp, baking Unity Localization tables into Udon |
| `com.logiccuteguy.clientnetsim` | ClientSim Net | `0.1.5` | 2022.3 | Multiplayer network simulator for VRChat ClientSim: remote puppet players, latency/jitter/loss, ownership, late join and a network debugger |
| `com.logiccuteguy.lcgnetwork` | LCG Network System | `0.1.0` | 2022.3 | Zone-scoped networking for VRChat worlds: normal UdonSharp, Udon Graph and Udon Assembly networking routed through zones |
| `com.logiccuteguy.openworld` | OpenWorld | `0.0.1` | 2022.3 | Chunk-grid world engine for VRChat: chunk streaming, impostors, GPU-instanced Blocks and runtime editing |
| `com.logiccuteguy.streamdata` | StreamData | `0.0.1` | 2022.3 | Streams a VRChat world's textures and lightmaps from the web after it loads, with publishing to GitHub Pages or your own host |
| `com.logiccuteguy.zonedraw` | ZoneDraw | `0.1.0` | 2022.3 | Click-to-draw invisible barrier walls and trigger zones, baked to plain colliders, with an UdonSharp API |

## Add the repository in VCC

1. Open the **VRChat Creator Companion**.
2. Go to **Settings > Packages > Add Repository**.
3. Paste `https://vpm.logiccuteguy.com/index.json` (or use the **Install via VCC** button on the site landing page).

VCC/ALCOM through this listing is the recommended installation method. LCGUdonSharp also publishes a named, validated package ZIP on GitHub Releases for local package references; GitHub's automatic **Source code (zip)** archive is not an installable package.

## Package details

### `com.logiccuteguy.helptools` — LogicCuteGuy Help Tools

- **Latest version**: 1.0.1 — [all releases](https://github.com/LogicCuteGuy/UnityHelpTools/releases)
- **License**: MIT
- **Keywords**: unity, editor, tools, vrchat
- **Repository**: [LogicCuteGuy/UnityHelpTools](https://github.com/LogicCuteGuy/UnityHelpTools)

| Version | Notes |
|---|---|
| `1.0.1` | Current release |
| `1.0.0` | Initial release |

Docs: [Overview](helptools/intro) · [Installation](helptools/install)

### `com.logiccuteguy.lcgudonsharp` — LCGUdonSharp

LCGUdonSharp **0.5.0** hooks the VRChat SDK's UdonSharp instead of replacing it. There is no installer and no SDK file is modified. It requires Worlds SDK `>=3.10.6 <3.11.0`. Compiler-side networking is removed (see [LCG Network System](./lcgnetwork/intro.md)), the SBP compatibility package is no longer needed, and the release contains no examples. Upgrading from 0.4.x or earlier needs extra steps: see [installation](./lcgudonsharp/install.md). The notes below about earlier versions are history.

0.3.12 warns instead of blocking when the installed VRChat Worlds SDK differs from the supported `3.10.5`: the payload (built from SDK 3.10.5) still installs, with a reminder that **Tools > LCGUdonSharp > Restore** reverts to the backed-up original UdonSharp. It also declares the **LCGUdonSharp Examples** sample in `package.json`, so Unity's Package Manager lists it — import it after automatic compiler installation completes.

LCGUdonSharp 0.3.10 installs an embedded **SBP compatibility 1.21.26** dependency through VPM before Unity compiles, preventing the VRChat SDK `ExtensionMethods` collision on fresh installs and upgrades. It is based on Unity SBP 1.21.25, preserves upstream source/GUIDs and the Unity Companion License, and survives `Library` regeneration. Unity Localization 1.4.5 remains supported. See [installation](./lcgudonsharp/install.md); manual installs require **both** release ZIPs.

LCGUdonSharp 0.3.9 adds [text and asset localization](./lcgudonsharp/localization.md): Unity String/Asset Tables baked into Udon, local language selection and fallbacks, dropdowns/callbacks, validated Smart Strings, and sprite/texture/audio/prefab variants. It also adds EN/TH/JA samples, legacy JSON tools, Unity Localization 1.4.5 and Scriptable Build Pipeline 1.21.25 dependencies, and build/worker-thread compatibility fixes. Rebuild the world after editing tables or updating.

LCGUdonSharp 0.3.8 adds nested and polymorphic [ScriptableObject data snapshots](./lcgudonsharp/scriptableobjects.md), runtime type tests and checked casts, cycle/depth validation, and a local equipment example. Rebuild all Udon programs and rebake scene/prefab data after updating because snapshot layouts now include runtime type tags.

- **Latest version**: 0.5.0 — [release](https://github.com/LogicCuteGuy/LCGUdonSharp/releases/tag/0.5.0)
- **License**: MIT
- **VPM dependency**: `com.vrchat.worlds` `>=3.10.6` (the compiler supports `>=3.10.6 <3.11.0`)
- **Repository**: [LogicCuteGuy/LCGUdonSharp](https://github.com/LogicCuteGuy/LCGUdonSharp)

An UdonSharp compiler extension for VRChat: C# interfaces, build-time async/await, synchronous try/catch/finally, lowered collections/JSON and extended language features. See [CHANGELOG.md](https://github.com/LogicCuteGuy/LCGUdonSharp/blob/main/CHANGELOG.md) for release history.

Docs: [Overview](lcgudonsharp/intro) · [Installation](lcgudonsharp/install)

### `com.logiccuteguy.digholeit` — DigHoleIt

DigHoleIt 0.7.0 adds Dig Pen prefabs, runtime tree/detail planting and erasing (including baked foliage), networked smoothing, a VRChat showcase, and Refresh Holes / Refresh Zones. Settings are local; VRChat edits are synchronized and replayed for late joiners.

- **Latest version**: 0.7.2 — [release](https://github.com/LogicCuteGuy/DigHoleIt/releases/tag/v0.7.2)
- **Unity**: 2022.3, Built-in Render Pipeline
- **VRChat dependencies**: `com.vrchat.worlds` `3.x.x` (`>=3.10.5`)
- **License**: MIT
- **Repository**: [LogicCuteGuy/DigHoleIt](https://github.com/LogicCuteGuy/DigHoleIt)

Install **0.7.2** through VCC/ALCOM from the [LogicCuteGuy VPM listing](https://vpm.logiccuteguy.com/index.json); refresh the listing first. Alternatively use `https://github.com/LogicCuteGuy/DigHoleIt.git#v0.7.2`, embed the tagged repository, or extract the named `com.logiccuteguy.digholeit-0.7.2.zip` from [the release](https://github.com/LogicCuteGuy/DigHoleIt/releases/tag/v0.7.2). Do not use the automatic source archive. For Git/ZIP installs in VRChat projects, install LCGUdonSharp first using its [installation guide](./lcgudonsharp/install.md).

Version 0.6.1 fixes bake/move/resize undo, terrain-hole seams, foliage shading and invalid edge collision meshes.

Docs: [Overview](digholeit/intro) · [Getting started](digholeit/getting-started)

### `com.logiccuteguy.blendproperty` — Blend Property

0.3.1: particles play in the Scene view when selected, random start colour from a gradient, no Read/Write needed for the emitter mesh, and Udon sync mode None.

0.2.1 is a documentation release: it adds step-by-step VCC/ALCOM installation and clarifies the Git/ZIP alternatives. Runtime code and example assets are unchanged from 0.2.0.

0.2.0 fixes VRChat panel compatibility: Control Panel and Cloth Panel now use `NoVariableSync`, so they can share a GameObject with the `Manual` Synced Control Panel. It also corrects the shader references in the example's baked GPU deform textures and refreshes the VRChat scene. Existing GPU/native physics features remain available.

- **Latest version**: 0.3.1 — [release](https://github.com/LogicCuteGuy/BlendProperty/releases/tag/v0.3.1)
- **Unity**: 2022.3 or newer
- **License**: MIT
- **Declared dependency**: `com.unity.ugui` `1.0.0`; optional ProBuilder/Unity Splines; Worlds SDK/UdonSharp for VRChat
- **Repository**: [LogicCuteGuy/BlendProperty](https://github.com/LogicCuteGuy/BlendProperty)

Install through the VPM listing in VCC/ALCOM, use `https://github.com/LogicCuteGuy/BlendProperty.git#v0.3.1`, embed at `Packages/com.logiccuteguy.blendproperty`, or extract the named `com.logiccuteguy.blendproperty-0.3.1.zip` release asset.

Choose one installation method per project to avoid duplicate copies; see the [step-by-step installation guide](./blendproperty/intro.md).

Docs: [Overview and setup](./blendproperty/intro.md) · [Modifiers](./blendproperty/modifiers.md) · [Runtime and builds](./blendproperty/runtime.md)

0.1.1 adds live GPU modifiers, cloth/soft body, fluids, hair, particles, paint/waves, destruction, ocean and interaction. Shared components now run natively without the Worlds SDK. Array/Curve accept optional Unity Splines; Array adds Split Copies and Collider Per Copy. Runtime controls can be shared without replicating full GPU simulation state. See [runtime/builds](./blendproperty/runtime.md) and [physics/materials](./blendproperty/physics.md).

### `com.logiccuteguy.wasm2hlsl` — WASM2HLSL for UdonSharp

WASM2HLSL 0.2.5 adds **Bake from source** (import settings, or `WasmImporter.Bake(path)`): each export's `@size`, `@traps`, argument names and doc are stored in the `.meta`, so a baked `.wasm` imports without its source and packages can ship without the `.rs` / `.c` files. See [CHANGELOG.md](https://github.com/LogicCuteGuy/WASM2HLSL/blob/0.2.5/CHANGELOG.md).

WASM2HLSL 0.2.4 fixes kernels that failed to compile on Vulkan (Quest/Android): generated shaders now compile with DXC there (`#pragma use_dxc vulkan`); other platforms are unchanged. WASM2HLSL 0.2.3 compiles f64 (double) kernels about 3× faster: add/subtract share one code path (~170 GPU instructions instead of ~490), so `Example/DeepZoom` compiles in 7.1 s instead of 23.5 s. Results are unchanged, bit for bit. See [CHANGELOG.md](https://github.com/LogicCuteGuy/WASM2HLSL/blob/0.2.3/CHANGELOG.md).

WASM2HLSL 0.2.0 reads big constant tables from a texture: `.rodata` of 1 KB or more (`static` / `const` tables, `include_bytes!`) is served from a `rom` texture set as `_WasmRom` instead of GPU registers, so it no longer counts toward the 64000-byte memory limit — no source changes needed. The **Texture Constants From (bytes)** import setting picks the threshold (default 1024; 0 keeps everything in registers). It also fixes audio examples dropping out on busy instances, Chroma write-ahead resync after a hitch (new `maxLead`, 131072-frame output ring), and a Udon exception in `WasmGpuRunner` when leaving a world. See [CHANGELOG.md](https://github.com/LogicCuteGuy/WASM2HLSL/blob/0.2.0/CHANGELOG.md).

WASM2HLSL 0.1.0 converts WebAssembly modules into HLSL shaders and runs them on the GPU from UdonSharp: drop a `.wasm` into `Assets/`, and the importer builds a shader/material/render texture per export inside the `.wasm` asset. A `WasmGpuRunner` sets arguments and input, blits once per pixel and reads results back through `VRCAsyncGPUReadback`. Kernels are written in Rust/C/Zig/AssemblyScript/TinyGo with `@size` and `@traps` source tags; `f32`/`f64`/`i64`/`v128` and reference types are supported with bit-exact results except GPU `f32` rounding.

- **Latest version**: 0.2.5 — [release](https://github.com/LogicCuteGuy/WASM2HLSL/releases/tag/0.2.5)
- **Unity**: 2022.3
- **License**: MIT
- **VPM dependency**: `com.vrchat.worlds` `3.x.x` (`>=3.10.5`)
- **Repository**: [LogicCuteGuy/WASM2HLSL](https://github.com/LogicCuteGuy/WASM2HLSL)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), use `https://github.com/LogicCuteGuy/WASM2HLSL.git#0.2.5`, embed at `Packages/com.logiccuteguy.wasm2hlsl`, or extract the named `com.logiccuteguy.wasm2hlsl-0.2.5.zip` release asset. Choose one installation method per project; install [LCGUdonSharp](./lcgudonsharp/install.md) first for Git/ZIP installs.

Docs: [Overview](./wasm2hlsl/intro.md) · [Getting started](./wasm2hlsl/getting-started.md)

### `com.logiccuteguy.uihud` — UIHUD

UIHUD 0.1.0 adds a HUD plus slide-in menus and 20+ UI widgets for VRChat worlds and standalone Unity games. One setup covers VR, desktop and mobile: player HUD, slide-in menus, world-space panels, hotbar, wrist/mobile buttons, style presets, menu and widget animations, and runtime widget creation from Udon. Everything runs locally (`NoVariableSync`).

0.1.2 relaxes the Worlds SDK dependency to `3.x.x` (`>=3.10.5`). 0.1.1 stretched the toggle checkmark to fill its checkbox and added a screenshot showcase to the README.

- **Latest version**: 0.2.0 — [release](https://github.com/LogicCuteGuy/UIHUD/releases/tag/0.2.0)
- **Unity**: 2022.3
- **License**: MIT
- **Dependencies**: `com.unity.textmeshpro` `3.0.6`, `com.unity.ugui` `1.0.0`, `com.unity.modules.physics` `1.0.0`, `com.unity.modules.xr` `1.0.0`
- **VPM dependency**: `com.vrchat.worlds` `3.x.x` (`>=3.10.5`)
- **Repository**: [LogicCuteGuy/UIHUD](https://github.com/LogicCuteGuy/UIHUD)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), use `https://github.com/LogicCuteGuy/UIHUD.git#0.2.0`, embed at `Packages/com.logiccuteguy.uihud`, or extract the named `com.logiccuteguy.uihud-0.2.0.zip` release asset. Choose one installation method per project.

Docs: [Overview](./uihud/intro.md) · [Getting started](./uihud/getting-started.md) · [Menus, hotbar and world panels](./uihud/menus-and-layout.md) · [Scripting](./uihud/scripting.md)

### `com.logiccuteguy.lcglocalization` — LCG Localization

LCG Localization 0.1.0 is the initial release. It bakes Unity String and Asset Tables into Udon, with direct manager calls, dropdowns, callbacks, Smart variables, sprite/texture/audio/prefab variants and fallbacks. It works with the VRChat SDK's UdonSharp; LCGUdonSharp is optional.

- **Latest version**: 0.1.0 — [release](https://github.com/LogicCuteGuy/LCGLocalization/releases/tag/0.1.0)
- **Unity**: 2022.3
- **License**: MIT
- **Dependencies**: `com.unity.localization` `1.4.5`, `com.unity.scriptablebuildpipeline` `1.21.25`
- **VPM dependencies**: `com.vrchat.worlds` `3.x.x` (`>=3.10.5`), `com.unity.scriptablebuildpipeline` `1.x.x` (`>=1.21.26`)
- **Repository**: [LogicCuteGuy/LCGLocalization](https://github.com/LogicCuteGuy/LCGLocalization)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), or use `https://github.com/LogicCuteGuy/LCGLocalization.git#0.1.0`. Choose one installation method per project.

Docs: [Overview](./lcglocalization/intro.md)

### `com.logiccuteguy.clientnetsim` — ClientSim Net

ClientSim Net 0.1.5 runs remote players' physics queries, `VRCInstantiate`, locomotion calls and `VRCObjectPool` spawns on their own world copy. 0.1.4 shows one body per player in every view, keeps a pickup in the controlled player's hand when you switch view, and makes synced pickup copies in other worlds kinematic. 0.1.3 stops `Immobilize` on a puppet from halting that puppet's Udon. 0.1.2 gives every player's world its own copy of all PlayerObjects, so PlayerObject sync and events run on each player's own client. 0.1.1 shows the other players as named capsules in every world; 0.1.0 was the initial release. It adds remote puppet players to VRChat's ClientSim, each running its own copy of the world, with latency, jitter and loss, real `RequestSerialization`/`OnDeserialization`, network event targets and rate limits, ownership, late join, pickups with ObjectSync, a network debugger and a sample test world.

- **Latest version**: 0.1.5 — [release](https://github.com/LogicCuteGuy/ClientSimNet/releases/tag/0.1.5)
- **Unity**: 2022.3
- **License**: MIT
- **VPM dependency**: `com.vrchat.worlds` `>=3.10.0`
- **Repository**: [LogicCuteGuy/ClientSimNet](https://github.com/LogicCuteGuy/ClientSimNet)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), or use `https://github.com/LogicCuteGuy/ClientSimNet.git#0.1.5`. Choose one installation method per project.

Docs: [Overview](./clientsimnet/intro.md) · [Using ClientSim Net](./clientsimnet/usage.md)

### `com.logiccuteguy.lcgnetwork` — LCG Network System

LCG Network System 0.1.0 is the initial release (preview), split out of LCGUdonSharp. Synced variables and network events of objects under an `LCGNetworkZone` reach only the players inside it. Normal `RequestSerialization`, `SendCustomNetworkEvent` and `NetworkCalling.CallingPlayer` are rerouted at build time for UdonSharp, Udon Graph and Udon Assembly; `[LCGPacket]` works with the SDK's UdonSharp. Not yet verified in a multi-client VRChat build.

- **Latest version**: 0.1.0 — [release](https://github.com/LogicCuteGuy/LCGNetwork/releases/tag/0.1.0)
- **Unity**: 2022.3
- **License**: MIT
- **VPM dependency**: `com.vrchat.worlds` `3.x.x` (`>=3.8.1`)
- **Repository**: [LogicCuteGuy/LCGNetwork](https://github.com/LogicCuteGuy/LCGNetwork)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), or use `https://github.com/LogicCuteGuy/LCGNetwork.git#0.1.0`. Choose one installation method per project.

Docs: [Overview](./lcgnetwork/intro.md) · [Using LCG Network](./lcgnetwork/usage.md)

### `com.logiccuteguy.openworld` — OpenWorld

OpenWorld 0.0.1 is the initial release. Chunk-grid world engine for VRChat: chunk streaming, impostors, GPU-instanced Blocks and runtime editing.

- **Latest version**: 0.0.1 — [release](https://github.com/LogicCuteGuy/OpenWorld/releases/tag/0.0.1)
- **Unity**: 2022.3
- **License**: MIT
- **VPM dependencies**: `com.vrchat.worlds` `3.x.x` (`>=3.10.5`), `com.logiccuteguy.streamdata` `>=0.0.1`
- **Repository**: [LogicCuteGuy/OpenWorld](https://github.com/LogicCuteGuy/OpenWorld)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), which also adds StreamData. For manual installs, see the [Overview](./openworld/intro.md). Don't use a Git URL: it doesn't add StreamData, and a read-only Git package can't create the DigHoleIt terrain asset.

Docs: [Overview](./openworld/intro.md) · [Getting started](./openworld/getting-started.md)

### `com.logiccuteguy.streamdata` — StreamData

StreamData 0.0.1 is the initial release. Streams a VRChat world's textures and lightmaps from the web after it loads, with publishing to GitHub Pages or your own host.

- **Latest version**: 0.0.1 — [release](https://github.com/LogicCuteGuy/StreamData/releases/tag/0.0.1)
- **Unity**: 2022.3
- **License**: MIT
- **VPM dependencies**: `com.vrchat.worlds` `3.x.x` (`>=3.10.5`)
- **Repository**: [LogicCuteGuy/StreamData](https://github.com/LogicCuteGuy/StreamData)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), or use `https://github.com/LogicCuteGuy/StreamData.git#0.0.1`. Choose one installation method per project.

Docs: [Overview](./streamdata/intro.md) · [Getting started](./streamdata/getting-started.md)

### `com.logiccuteguy.zonedraw` — ZoneDraw

ZoneDraw 0.1.0 is the initial release. Click-to-draw invisible barrier walls and trigger zones, baked to plain colliders, with an UdonSharp API.

- **Latest version**: 0.1.0 — [release](https://github.com/LogicCuteGuy/ZoneDraw/releases/tag/0.1.0)
- **Unity**: 2022.3
- **License**: MIT
- **VPM dependencies**: `com.vrchat.worlds` `3.x.x` (`>=3.10.5`)
- **Repository**: [LogicCuteGuy/ZoneDraw](https://github.com/LogicCuteGuy/ZoneDraw)

Install through the VPM listing in VCC/ALCOM (refresh the listing first), or use `https://github.com/LogicCuteGuy/ZoneDraw.git#0.1.0`. Choose one installation method per project.

Docs: [Overview](./zonedraw/intro.md) · [Getting started](./zonedraw/getting-started.md)
