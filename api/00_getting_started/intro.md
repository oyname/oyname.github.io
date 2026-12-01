# Welcome to KROM Engine

KROM is a modern C++20 engine focused on:
- Data-oriented ECS (archetype storage, typed components, views)
- Render-graph-based rendering with a staged, inspectable frame pipeline
- Modularity: backends, render features and gameplay systems are AddOns
- A complete game workflow: in-app ImGui editor, C++ scripts, Jolt physics, audio, project export

## Platforms and backends

| | Status |
|---|---|
| Windows | supported (Win32 platform layer, optionally GLFW) |
| Direct3D 11 | supported |
| Vulkan | supported (Win32 or GLFW window) |
| Linux | planned, through Vulkan + GLFW |
| OpenGL | removed — the engine no longer ships an OpenGL backend |

Shaders are written once in HLSL and compiled for both DX11 (DXBC) and Vulkan (SPIR-V).

## Two ways to use KROM

1. **`krom.h` wrapper** (`Krom::` functions) — one call opens a window with the full
   renderer (Forward+, shadows, GTAO, SSR, IBL, …) and a game loop. See
   [Quick Start](../08_wrapper/quick_start).
2. **Direct engine path** — you build the ECS world, register components and render
   features yourself and drive `PlatformRenderLoop`. See [Render Loop](../03_renderer/render_loop).

Most games are made in the **editor**: scenes, materials, prefabs and scripts are authored
there, *Play* runs the game inside the editor and *Export* builds a standalone release.

## Who is KROM for?
- Developers looking for a lightweight, extensible engine with readable source
- Learners who want to understand how a modern renderer and ECS fit together
- Small game projects that want an editor plus plain C++ gameplay code

## What you should know
- C++20 fundamentals
- Basic understanding of ECS & rendering
- CMake build system
