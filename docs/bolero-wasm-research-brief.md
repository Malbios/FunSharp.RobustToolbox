# Bolero WebAssembly client feasibility brief

This document summarizes the RobustToolbox client subsystems that a browser-based Bolero/WebAssembly front end would need to reproduce. It is meant to help another AI assistant (with web access) investigate whether the current graphical client feature set can be supported in a WebAssembly + WebGL/WebGPU environment.

## Current desktop client architecture snapshot

- **Rendering core ("Clyde"):** The OpenGL 4 renderer manages frame orchestration, resource hot-reload, shader compilation, and lighting; it wires deeply into the entity/component runtime and shared services. 【F:Robust.Client/Graphics/Clyde/Clyde.cs†L7-L90】【F:Robust.Client/Graphics/Clyde/Clyde.LightRendering.cs†L1-L86】
- **Windowing backends:** Two native implementations (GLFW and SDL3) provide window creation, input routing, cursor/IME handling, and monitor management, with threading constraints and platform-specific behavior. 【F:Robust.Client/Graphics/Clyde/Windowing/Glfw.cs†L1-L86】【F:Robust.Client/Graphics/Clyde/Windowing/Sdl3.cs†L1-L103】
- **OpenGL context management:** Robust ANGLE/Direct3D interop for Windows provides fallback to D3D11 surfaces and custom swap-chain handling; other platforms use native OpenGL contexts. 【F:Robust.Client/Graphics/Clyde/GLContext/GLContextAngle.cs†L1-L110】
- **Audio:** Runtime audio is powered by OpenAL contexts and EFX extensions, with live reloading of streamed assets and per-device configuration. 【F:Robust.Client/Audio/AudioManager.cs†L1-L88】
- **Input and key binding:** InputManager loads, saves, and resolves keybindings with UI integration, relying on native event streams from the windowing backends. 【F:Robust.Client/Input/InputManager.cs†L1-L86】
- **Resource management:** ResourceCache loads textures, shaders, audio, and other assets from the content repository with fallback logic and hot reload support. 【F:Robust.Client/ResourceManagement/ResourceCache.cs†L1-L86】
- **Networking:** The engine targets Lidgren UDP sockets and custom handshake logic, which assumes raw socket access and MTU tuning. 【F:Robust.Shared/Network/NetManager.cs†L600-L676】
- **Build-time XAML toolchain:** Client UI views are compiled via XamlX, with generated partial classes injected during MSBuild using custom tooling. 【F:Robust.Client/Robust.Client.csproj†L30-L67】【F:Robust.Client.UserInterface/XAML/RobustXamlLoader.cs†L1-L13】

## Major graphical features to account for

1. **Deferred 2D/2.5D lighting and shadow maps** – Clyde renders high-resolution FOV and shadow maps via multiple render targets, stencil buffers, and custom GLSL pipelines (shadow map size up to 2048). Any WASM renderer must expose comparable capabilities (e.g., WebGL2+ with floating point textures or WebGPU). 【F:Robust.Client/Graphics/Clyde/Clyde.LightRendering.cs†L1-L86】
2. **Shader hot reload and runtime compilation** – Shader files (`*.swsl`) are reloaded on content changes, implying the need for dynamic shader compilation or precompiled shader variants accessible in a browser. 【F:Robust.Client/Graphics/Clyde/Clyde.cs†L52-L85】
3. **Render target management and post-processing** – Clyde constructs multiple framebuffer-backed render textures and samplers to composite final frames, requiring support for framebuffer blitting and custom samplers. 【F:Robust.Client/Graphics/Clyde/Clyde.RenderTargets.cs†L1-L120】【F:Robust.Client/Graphics/Clyde/Clyde.Rendering.cs†L1-L80】
4. **Multi-window support** – The engine manages main and auxiliary windows (e.g., for tools), using GLFW/SDL features such as window icons, DPI awareness, and multi-monitor enumerations. Browser environments typically provide a single canvas and limited multi-window APIs. 【F:Robust.Client/Graphics/Clyde/Windowing/Glfw.Windows.cs†L1-L120】【F:Robust.Client/Graphics/Clyde/Windowing/Sdl3.Window.cs†L1-L120】
5. **Hardware cursor and IME integration** – Direct control over cursor shapes, raw mouse input, and IME behavior is used for in-game UI; verifying equivalent capabilities in Web APIs is crucial. 【F:Robust.Client/Graphics/Clyde/Windowing/Glfw.Cursors.cs†L1-L120】【F:Robust.Client/Graphics/Clyde/Windowing/Sdl3.Event.cs†L1-L120】
6. **Advanced OpenGL features** – Uniform buffers, instanced drawing, integer textures, and ANGLE interop are used extensively; mapping these to WebGL/WebGPU support (and browser availability) is a key research area. 【F:Robust.Client/Graphics/Clyde/Clyde.cs†L38-L58】【F:Robust.Client/Graphics/Clyde/GLObjects/Clyde.UniformBuffer.cs†L1-L120】

## Non-visual subsystems affecting feasibility

- **Audio pipeline** – The client expects OpenAL-level control (spatialization, filters, EFX). Any Web solution must determine whether WebAudio or another API can offer comparable features and latency. 【F:Robust.Client/Audio/AudioManager.cs†L1-L88】
- **Networking transport** – The current UDP-based networking model will not run directly inside browsers (which expose only TCP/WebSocket/WebTransport). Research is needed on whether a compatibility shim exists or if a proxy server is required. 【F:Robust.Shared/Network/NetManager.cs†L600-L676】
- **File system and asset streaming** – ResourceCache assumes synchronous file/pack access to YAML, textures, sounds, shaders, etc., with hot reloads triggered by file system watchers. Browsers will require a different asset packaging and live-update story. 【F:Robust.Client/ResourceManagement/ResourceCache.cs†L1-L86】【F:Robust.Client/Graphics/Clyde/Clyde.cs†L58-L78】
- **UI framework expectations** – UI logic is currently composed with XAML and XamlX source generation, plus Avalonia-style layout concepts. Bolero/Elmish would represent a shift to declarative HTML/SVG or Canvas rendering, so parity work must be scoped carefully. 【F:Robust.Client/Robust.Client.csproj†L30-L67】【F:Robust.Client.UserInterface/XAML/RobustXamlLoader.cs†L1-L13】
- **Native packaging and DLL maps** – Various native libraries (OpenAL, SDL, TerraFX, SharpFont) are dynamically loaded, with platform-specific DLL remapping. WASM builds would instead rely on JavaScript/wasm modules and browser APIs. 【F:Robust.Client/Robust.Client.csproj†L9-L67】【F:Robust.Client/Graphics/Clyde/Clyde.DllMap.cs†L1-L60】

## Research prompts for the assistant with web access

1. **Rendering API parity** – Catalog which Clyde OpenGL features (UBOs, sampler objects, instanced drawing, MRT, sRGB, occlusion queries, etc.) are required, and verify WebGL2/WebGPU support status across major browsers.
2. **Lighting and shader translation** – Investigate whether the `.swsl` shader language can be cross-compiled to GLSL ES/WebGPU WGSL or if a transpilation pipeline exists.
3. **Windowing/input constraints** – Determine how browser APIs handle raw mouse input, relative pointer lock, IME support, and multi-monitor awareness, and whether they can emulate the existing functionality.
4. **Audio equivalence** – Assess WebAudio’s ability to replicate OpenAL features such as environmental effects, positional audio, and streaming with low latency.
5. **Networking strategy** – Explore options for running the Lidgren-based protocol via WebSockets/WebTransport bridges, or identify precedent for UDP emulation in browsers.
6. **Asset delivery and hot reload** – Research packaging workflows (service workers, IndexedDB caching, streaming) to replace the ResourceCache file I/O and reload behavior.
7. **UI migration path** – Evaluate how existing UI layouts and styles could be reproduced in Bolero, and what engine-side services (e.g., focus management, control trees) would need to be rewritten.
8. **Performance considerations** – Look for browser performance limits (threading, memory limits, WebAssembly SIMD) that might affect entity updates, rendering throughput, or audio mixing compared to the native client.
9. **Native tool parity** – Identify which tooling scenarios currently rely on CefGlue (e.g., debugging overlays) and whether equivalent features can be provided within a browser-hosted Bolero app.

## Deliverables expected from the follow-up research

- A compatibility matrix mapping each native subsystem to candidate browser/WebAssembly technologies, highlighting gaps that require redesign.
- Recommendations on whether WebGL2 is sufficient or if WebGPU adoption is mandatory for feature parity.
- Implementation notes or references to similar projects (e.g., WebAssembly ports of OpenGL engines) that demonstrate solutions to the identified challenges.
- Proposed architecture changes for networking, asset loading, and UI that would keep the gameplay experience close to the native client while operating within browser constraints.
