# Making a Game in the Editor

The KROM editor (`krom_editor_dx11` / `krom_editor_vulkan`) is where games are built:
scenes, materials, prefabs, animation and scripts are authored there, *Play* runs the game
inside the editor and *Export* produces a standalone release. Code is only needed for
gameplay — as C++ scripts.

This section is for **editor users**. You do not need the engine pages (ECS, renderer,
device) to make a game; the parts of the API you touch are listed below.

---

## What you need from the API

| Task | Page |
|---|---|
| Write gameplay code | [Scripts](../07_gameplay/scripts) — the `IScriptContext` API |
| Make things move, collide, fall | [Physics](../07_gameplay/physics) |
| Sounds and music | [Audio](../07_gameplay/audio) |
| Switch levels, spawn prefabs, export | [Scenes, Prefabs and Projects](../07_gameplay/scenes_prefabs) |
| Let an AI assistant look into the editor | [Editor MCP Server](mcp) |

---

## Projects

A project is a folder under `projects/` with a `krom-project.json`:

```json
{
  "name": "MyGame",
  "runtimeTarget": "MyGame",
  "backend": "vulkan",
  "assetRoot": "Assets",
  "...": "scene order, project settings"
}
```

Everything the game uses lives below `Assets/` (scenes, scripts, materials, models,
textures, audio, prefabs). The project settings hold the start scene and scene order, and
the rendering defaults (shadow quality, GTAO, SSR, MSAA, post-AA, …) that the game starts
with.

---

## Working with scenes

- **Hierarchy** lists the entities of the open scene; **Inspector** shows and edits the
  components of the selection. Several entities can be selected and edited together.
- Models (`.glb` / `.gltf`), prefabs, materials, scripts and audio files are dragged from
  the asset browser into the scene, onto entities or onto inspector fields.
- Scene-wide settings — environment/sky, exposure, color grading — are edited in the
  inspector of the scene. Post-process volumes change them per area.
- Scenes are saved as `.json`; the exported game reads them as `.kscene`.

## Materials

Materials are edited only in the **material editor** (also as a node graph). The
inspector just assigns a material to a mesh slot; a variation is made by copying the
material. Materials are `.mat` files under `Assets/Materials`.

## Scripts

Create a script header under `Assets/Scripts`. A class deriving from
`engine::script::ComponentScript` becomes a script, its public variables become inspector
fields (see [Scripts](../07_gameplay/scripts)). Add it to an entity in the inspector. The
editor writes `generated/ScriptBindings.cpp` for you.

## Animation

Skinned models bring their clips along. Animation controllers (states, transitions,
parameters, clip events) are built in the animation window; scripts drive them with
`ctx.SetAnimationFloat/Bool/Trigger`, `ctx.CrossFadeAnimation`, ….

## Play

*Play* runs the game in the editor with the same game loop as the exported game
(`GameSimulation`): scripts, physics, animation, audio and particles. Leaving *Play*
restores the scene.

## Export

*Export* builds a Release runtime of the project, copies it with the content to
`<Project>/Build/<config>-<backend>/`, and precompiles all shaders in a hidden warm-up run.
The exported folder runs on a player's PC without the Vulkan SDK, shader compilers or an
installed Visual C++ redistributable. Logs are written to `logs/<exe>.log` next to the
executable.

---

## Good to know

- The editor writes its log to `logs/krom_editor_<backend>.log` next to its executable.
- `F12` is the Windows debugger break key and is not used by the editor.
- Release editor builds start much faster than Debug builds.
