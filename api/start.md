# KROM API Reference

Pick the part that matches how you use KROM. The sidebar is grouped the same way.

| I want to … | Start with |
|---|---|
| make a game in the **editor** — scenes, materials, C++ scripts, *Play*, *Export* | [Making a Game in the Editor](09_editor/overview) |
| write a program with the **`krom.h` wrapper** — `Krom::Graphics`, `Krom::Run`, … | [Quick Start](08_wrapper/quick_start) · [`krom.h` Reference](08_wrapper/reference) |
| work **on or with the engine itself** — ECS, renderer, backends, AddOns | [Render Loop](03_renderer/render_loop) · [World](01_core/world) |

---

## Editor users

Code is only written as scripts. Everything else happens in the editor.

- [Scripts](07_gameplay/scripts) — `ComponentScript` and the `IScriptContext` gameplay API
- [Physics](07_gameplay/physics) · [Audio](07_gameplay/audio) · [Scenes, Prefabs and Projects](07_gameplay/scenes_prefabs)
- [Editor MCP Server and AI Assistant](09_editor/mcp)

## Wrapper users

One call sets up window, renderer and game loop; scripts work the same as in the editor.

- [Quick Start](08_wrapper/quick_start) → [`krom.h` Reference](08_wrapper/reference)
- [Scripts](07_gameplay/scripts), [Physics](07_gameplay/physics), [Audio](07_gameplay/audio)

## Engine developers

- [Build & Setup](00_getting_started/build)
- Core: [World](01_core/world), [Component](01_core/component), [System](01_core/system)
- Renderer: [Render Loop](03_renderer/render_loop), [Render Features](03_renderer/render_features), [Device](03_renderer/device), [Material](03_renderer/material)
- Extending: [AddOn API Reference](06_advanced/addon_ref), [AddOn Implementation](06_advanced/custom_addons), [Shader](06_advanced/shader_system)

---

For the whole picture on one page see the [API Overview](https://oyname.github.io/apioverview.html)
and the [Architecture](https://oyname.github.io/architecture.html) document.

**Platforms:** Windows with Direct3D 11 or Vulkan. OpenGL is no longer part of the engine;
Linux is planned through Vulkan.
