<!--
  Sidebar of apiref.html. A line starting with one hash is a section, two hashes a
  sub-group, a dash with a markdown link an entry (path below api/ without .md).
  The start page without selection is api/start.md.
-->

# Getting Started
- [Intro](00_getting_started/intro)
- [Build & Setup](00_getting_started/build)

---

# Editor users

Everything needed to build a game in the editor. Code is only written as scripts.

- [Making a Game in the Editor](09_editor/overview)
- [Scripts](07_gameplay/scripts) — `ComponentScript` and the `IScriptContext` gameplay API
- [Physics](07_gameplay/physics) — rigid bodies, colliders, character controller
- [Audio](07_gameplay/audio)
- [Scenes, Prefabs and Projects](07_gameplay/scenes_prefabs) — scene switching, prefabs, export
- [Editor MCP Server and AI Assistant](09_editor/mcp)

---

# Wrapper users

Programs written against `krom.h`: one call sets up window, renderer and game loop.

- [Quick Start](08_wrapper/quick_start)
- [krom.h Reference](08_wrapper/reference) — every `Krom::` function by topic
- [Scripts](07_gameplay/scripts) — gameplay code that also runs in the editor
- [Physics](07_gameplay/physics)
- [Audio](07_gameplay/audio)
- [Scenes, Prefabs and Projects](07_gameplay/scenes_prefabs)

---

# Engine developers

The C++ engine API: the direct engine path, the renderer internals and writing AddOns.

## Core API
- [World](01_core/world)
- [Entity](01_core/entity)
- [Component](01_core/component)
- [System](01_core/system)

## Scene Management
- [Transform](02_scene/transform)
- [Hierarchy](02_scene/hierarchy)
- [Bounds](02_scene/bounds)

## Renderer
- [Render Loop](03_renderer/render_loop) — `PlatformRenderLoop`, `RenderSystem`, `RenderView`
- [Render Features](03_renderer/render_features) — forward, shadows, GTAO, SSR, probes, GI, post
- [Device](03_renderer/device)
- [Material](03_renderer/material)
- [IBL / Environment](03_renderer/ibl)
- [RenderGraph](03_renderer/rendergraph)
- [Pipeline](03_renderer/pipeline)

## Platform Layer
- [Hello Window](00_getting_started/hello_window)
- [Window](04_platform/window)
- [Input](04_platform/input)
- [Filesystem](04_platform/filesystem)

## Assets
- [Pipeline](05_assets/pipeline)
- [Mesh](05_assets/mesh)
- [Texture](05_assets/texture)

## Advanced
- [Job System](06_advanced/jobs)
- [Serialization](06_advanced/serialization)
- [Shader](06_advanced/shader_system)
- [AddOn API Reference](06_advanced/addon_ref)
- [AddOn Implementation](06_advanced/custom_addons)

## Gameplay internals
The gameplay pages above also have an "Engine developers" part each:
`physics::PhysicsWorld`, `audio::AudioSystem`, prefab and serialization functions.
