---
sidebar_position: 1
slug: /
---

# LogicCuteGuy VRC/Unity

<div style={{display: 'flex', justifyContent: 'center', marginBottom: '2rem'}}>
  <img src="/img/icon.png" alt="LogicCuteGuy avatar" style={{borderRadius: '50%', width: '150px', height: '150px', objectFit: 'cover', border: '4px solid var(--ifm-color-primary)', boxShadow: '0 0 20px rgba(139, 92, 246, 0.3)'}} />
</div>

Welcome to the central repository for **LogicCuteGuy** Unity and VRChat development tools. We provide a suite of utilities designed to enhance workflows, optimize performance, and simplify world-building.

<div style={{padding: '3rem 0', display: 'flex', flexDirection: 'column', gap: '1.5rem', alignItems: 'center', background: 'var(--glass-bg)', borderRadius: '2rem', border: '1px solid var(--glass-border)', margin: '2rem 0'}}>
  <h2 style={{margin: 0, fontSize: '1.8rem', fontWeight: 800}}>Quick Installation</h2>
  <p style={{opacity: 0.8, textAlign: 'center', maxWidth: '500px'}}>Add our repository to your VRChat Creator Companion to access and update all our tools with one click.</p>
  
  <a href="vcc://vpm/addRepo?url=https://vpm.logiccuteguy.com/index.json" className="button--vcc" style={{fontSize: '1.2rem', padding: '16px 36px'}}>
    <span>Install via VCC</span>
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="3" strokeLinecap="round" strokeLinejoin="round"><path d="M5 12h14"></path><path d="M12 5l7 7-7 7"></path></svg>
  </a>
  
  <span style={{fontSize: '0.9rem', opacity: 0.6}}>Supports Unity 2022.3.x & VCC</span>
</div>

[Get a square VCC embed for BOOTH](/booth-embed).

## Available Projects

All twelve packages are published in the [LogicCuteGuy VPM Listing](./packages.md) (`https://vpm.logiccuteguy.com/index.json`). DigHoleIt also publishes a Git tag and named GitHub Release package.

### [Help Tools](./helptools/intro.md) — `com.logiccuteguy.helptools` v1.0.1
A collection of 15+ professional editor utilities for lightmap scaling, asset analysis, shader mapping, and hierarchical organization.

### [LCGUdonSharp](./lcgudonsharp/intro.md) — `com.logiccuteguy.lcgudonsharp` v0.5.0

LCGUdonSharp **0.5.0** hooks the VRChat SDK's UdonSharp instead of replacing it. There is no installer and no SDK file is modified. It requires Worlds SDK `>=3.10.6 <3.11.0`. Compiler-side networking is removed (see [LCG Network System](./lcgnetwork/intro.md)), the SBP compatibility package is no longer needed, and the release contains no examples. Upgrading from 0.4.x or earlier needs extra steps: see [installation](./lcgudonsharp/install.md). The notes below about earlier versions are history.

LCGUdonSharp 0.3.12 warns instead of blocking when the installed VRChat Worlds SDK differs from the supported `3.10.5`: the payload (built from SDK 3.10.5) still installs, with a reminder that **Tools > LCGUdonSharp > Restore** reverts to the backed-up original UdonSharp. It also declares the **LCGUdonSharp Examples** sample in `package.json`, so Unity's Package Manager lists it — import it after automatic compiler installation completes.

LCGUdonSharp 0.3.10 installs an embedded **SBP compatibility 1.21.26** dependency through VPM before Unity compiles, preventing the VRChat SDK `ExtensionMethods` collision on fresh installs and upgrades. It is based on Unity SBP 1.21.25, preserves upstream source/GUIDs and the Unity Companion License, and survives `Library` regeneration. Unity Localization 1.4.5 remains supported. See [installation](./lcgudonsharp/install.md); manual installs require **both** release ZIPs.

LCGUdonSharp 0.3.9 adds [text and asset localization](./lcgudonsharp/localization.md): Unity String/Asset Tables baked into Udon, local language selection and fallbacks, dropdowns/callbacks, validated Smart Strings, and sprite/texture/audio/prefab variants. It also adds EN/TH/JA samples, legacy JSON tools, Unity Localization 1.4.5 and Scriptable Build Pipeline 1.21.25 dependencies, and build/worker-thread compatibility fixes. Rebuild the world after editing tables or updating.

LCGUdonSharp 0.3.8 adds nested and polymorphic [ScriptableObject data snapshots](./lcgudonsharp/scriptableobjects.md), runtime type tests and checked casts, cycle/depth validation, and a local equipment example. Rebuild all Udon programs and rebake scene/prefab data after updating because snapshot layouts now include runtime type tags.

An UdonSharp compiler extension for VRChat: C# interfaces, build-time async/await, synchronous try/catch/finally, lowered collections/JSON and extended language features.

### [DigHoleIt](./digholeit/intro.md) — `com.logiccuteguy.digholeit` v0.7.2

DigHoleIt 0.7.0 adds Dig Pen prefabs, runtime tree/detail planting and erasing (including baked foliage), networked smoothing, a VRChat showcase, and Refresh Holes / Refresh Zones. Settings are local; VRChat edits are synchronized and replayed for late joiners.

Version 0.7.2 is available through VPM and GitHub. See [installation](./digholeit/getting-started.md).
Diggable voxel terrain for Unity: runtime holes, tunnels, caves, soil and terrain-layer painting, with synchronized VRChat edits and a separate standalone C# runtime.

### [BlendProperty](./blendproperty/intro.md) — `com.logiccuteguy.blendproperty` v0.3.1

0.3.1: particles play in the Scene view when selected, random start colour from a gradient, no Read/Write needed for the emitter mesh, and Udon sync mode None.

0.2.1 is a documentation release: it adds step-by-step VCC/ALCOM installation and clarifies the Git/ZIP alternatives. Runtime code and example assets are unchanged from 0.2.0.

0.2.0 fixes VRChat panel compatibility: Control Panel and Cloth Panel now use `NoVariableSync`, so they can share a GameObject with the `Manual` Synced Control Panel. It also corrects the shader references in the example's baked GPU deform textures and refreshes the VRChat scene. Existing GPU/native physics features remain available.

Mesh modifier stacks and GPU physics for Unity, with shared VRChat/native standalone components. [Setup](./blendproperty/intro.md) · [Runtime](./blendproperty/runtime.md) · [Physics](./blendproperty/physics.md).

### [WASM2HLSL](./wasm2hlsl/intro.md) — `com.logiccuteguy.wasm2hlsl` v0.2.5

WASM2HLSL 0.2.5 adds **Bake from source**: a baked `.wasm` imports without its source, so packages can ship without the `.rs`. WASM2HLSL 0.2.4 fixes kernels that failed to compile on Vulkan (Quest/Android) by compiling them with DXC. WASM2HLSL 0.2.3 compiles f64 (double) kernels about 3× faster (`Example/DeepZoom`: 23.5 s → 7.1 s). WASM2HLSL 0.2.2 relaxes the Worlds SDK dependency to `3.x.x` (`>=3.10.5`). WASM2HLSL 0.2.0 reads big constant tables from a texture: `.rodata` of 1 KB or more no longer counts toward the 64000-byte memory limit, lifting the size limit for bigger modules. `.wasm` modules are translated to HLSL in the editor and executed once per pixel from UdonSharp via Blit + async GPU readback.

Run WebAssembly on the GPU in VRChat worlds — write kernels in Rust/C/Zig instead of hand-written HLSL. [Overview](./wasm2hlsl/intro.md) · [Getting started](./wasm2hlsl/getting-started.md).

### [UIHUD](./uihud/intro.md) — `com.logiccuteguy.uihud` v0.2.0

HUD + slide-in menus and UI widgets for VRChat worlds and standalone Unity games. One setup works on VR, desktop and mobile: player HUD, slide-in menus, world-space panels, hotbar, style presets, and runtime widgets from Udon.

UIHUD **0.2.0** fixes menu and HUD behaviour (typing no longer triggers menu keys, VR menus open level), adds Show HUD toggle sync and expands the examples. 0.1.2 relaxed the Worlds SDK dependency to `3.x.x` (`>=3.10.5`). 0.1.1 stretched the toggle checkmark to fill its checkbox and added a screenshot showcase to the README.

[Overview](./uihud/intro.md) · [Getting started](./uihud/getting-started.md).

### [LCG Localization](./lcglocalization/intro.md) — `com.logiccuteguy.lcglocalization` v0.1.0

Text and asset localization for UdonSharp: Unity String and Asset Tables bake into Udon, with dropdowns, callbacks, Smart variables and fallbacks. Works with the VRChat SDK's UdonSharp and with LCGUdonSharp.

[Overview](./lcglocalization/intro.md).

### [ClientSim Net](./clientsimnet/intro.md) — `com.logiccuteguy.clientnetsim` v0.1.3

Multiplayer network simulator for VRChat's ClientSim: remote puppet players with their own world copy, latency/jitter/loss, real synced-variable and event delivery, ownership, late join, pickups, and a network debugger. Catches networking bugs in one editor before you upload.

[Overview](./clientsimnet/intro.md) · [Using ClientSim Net](./clientsimnet/usage.md).

### [LCG Network System](./lcgnetwork/intro.md) — `com.logiccuteguy.lcgnetwork` v0.1.0

Zone-scoped networking for VRChat worlds. Normal UdonSharp, Udon Graph and Udon Assembly networking is routed through zones at build time, so synced variables and events reach only the players inside. Preview.

[Overview](./lcgnetwork/intro.md) · [Using LCG Network](./lcgnetwork/usage.md).

### [OpenWorld](./openworld/intro.md) — `com.logiccuteguy.openworld` v0.0.1

Chunk-grid world engine for VRChat: chunk streaming, impostors, GPU-instanced Blocks and runtime editing.

[Overview](./openworld/intro.md) · [Getting started](./openworld/getting-started.md).

### [StreamData](./streamdata/intro.md) — `com.logiccuteguy.streamdata` v0.0.1

Streams a VRChat world's textures and lightmaps from the web after it loads, with publishing to GitHub Pages or your own host.

[Overview](./streamdata/intro.md) · [Getting started](./streamdata/getting-started.md).

### [ZoneDraw](./zonedraw/intro.md) — `com.logiccuteguy.zonedraw` v0.1.0

Click-to-draw invisible barrier walls and trigger zones, baked to plain colliders, with an UdonSharp API.

[Overview](./zonedraw/intro.md) · [Getting started](./zonedraw/getting-started.md).

See the [full package list](./packages.md) for versions, dependencies, and repositories.

---

## Support & Community
- **GitHub**: [LogicCuteGuy Repository](https://github.com/LogicCuteGuy)
- **Updates**: Follow us for the latest tool releases and performance optimizations.
