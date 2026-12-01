# Asset Pipeline

`engine::assets::AssetPipeline`

Loads mesh, texture, shader, material and scene assets from disk, uploads them to the
GPU, and tracks modification timestamps for hot-reload. The pipeline works with an
`AssetRegistry` that stores the CPU-side data and an `IDevice` that receives GPU uploads.

---

## Setup

```cpp
assets::AssetRegistry registry;
assets::AssetPipeline pipeline(registry, loop.GetRenderSystem().GetDevice(), &fs);

pipeline.SetAssetRoot("assets/");
pipeline.RegisterMeshImporter(std::make_unique<addons::gltf::GltfImporter>());
pipeline.SetJobSystem(&jobs);   // optional: compile shader caches on worker threads

// let the renderer resolve shaders and environments through the same registry
loop.GetRenderSystem().SetAssetRegistry(&registry);
```

The filesystem argument is optional. When omitted, an internal `StdFilesystem` is used.

---

## Loading assets

```cpp
MeshHandle     mesh    = pipeline.LoadMesh    ("models/crate.glb");
TextureHandle  albedo  = pipeline.LoadTexture ("textures/crate.png");
TextureHandle  normal  = pipeline.LoadTexture ("textures/crate_n.png", assets::TextureLoadRole::NormalMap);
ShaderHandle   vs      = pipeline.LoadShader  ("shaders/pbr_lit.vs.hlsl");
MaterialHandle mat     = pipeline.LoadMaterial("materials/Crate.mat");
```

All load functions are `[[nodiscard]]`. Handles are valid immediately after the call. GPU
upload is deferred — call `UploadPendingGpuAssets()` before rendering.

| Function | Notes |
|---|---|
| `LoadMesh(path)` | needs a registered importer for the extension (glTF ships with the engine); imported meshes are cached as `.kmesh` for faster reloads |
| `LoadTexture(path, role)` | `TextureLoadRole::Auto`, `LinearData` (roughness, masks), `NormalMap` |
| `LoadShader(path, fallbackStage)` | HLSL source; stage is taken from the file name (`.vs.hlsl`, `.ps.hlsl`, …) or the fallback |
| `LoadMaterial(path)` | a `.mat` file as written by the material editor |
| `LoadMaterialSource(json)` | a material from JSON text |
| `ImportBundle(path)` | full import (meshes, materials, skeletons, animation clips, scene nodes) through the matching importer |
| `HasMeshImporterFor(path)` | whether a registered importer handles the extension |

---

## Importers

Mesh importers are format-agnostic plug-ins (`IAssetImporter`). `ImportBundle()` and
`LoadMesh()` pick the importer by file extension.

The engine ships **one** importer: `engine::addons::gltf::GltfImporter` for `.gltf` and
`.glb` (meshes, PBR materials, textures, skins and animations). Other formats need an
importer of your own.

---

## Uploading to the GPU

```cpp
pipeline.BuildPendingShaderCaches();   // compile queued shaders
pipeline.UploadPendingGpuAssets();     // push CPU assets to the GPU
```

`UploadPendingGpuAssets` transfers all loaded CPU assets that have not yet been uploaded.
Call it once per frame before rendering, or after loading a batch of assets.

GPU handles are separate from CPU handles:

```cpp
TextureHandle gpuTex = pipeline.GetGpuTexture(albedo);
ShaderHandle  gpuVS  = pipeline.GetGpuShader(vs);
```

Pass GPU handles to `IDevice` and material bindings. Pass CPU handles to the registry for
asset data queries.

---

## Shader cache

```cpp
pipeline.BuildShaderCache(vs, assets::ShaderTargetProfile::DirectX11_SM5);
pipeline.BuildPendingShaderCaches();
```

Pre-compiles shader variants to bytecode and stores them on disk (`shader-bin/`). The cache
key hashes paths relative to the engine asset folder or the cache folder, so a moved game
folder keeps its cache. Exported games ship a warmed-up cache, so the player's PC never
needs the shader compilers.

---

## Loading a scene

```cpp
Scene scene(world);
pipeline.LoadScene("Scenes/Level01.kscene", scene);
```

Deserializes entities and components into the world (`.json` from the editor or
`.kscene` from an export — same format). Mesh and material references are resolved
through the registry. AddOns can extend scene loading with
`RegisterSceneDirectiveHandler`.

---

## Hot-reload

```cpp
// Call once per frame (or on a timer)
pipeline.PollHotReload();
```

Compares `lastModifiedTimestamp` values against the values stored in each asset. Assets
whose files have changed on disk are reloaded and their GPU resources are re-uploaded on
the next `UploadPendingGpuAssets` call.

---

## Asset states

| State | Meaning |
|---|---|
| `Unloaded` | Not yet requested |
| `Loading` | In progress |
| `Loaded` | CPU data available |
| `Failed` | Load error |
| `Evicted` | Previously loaded, GPU resource outdated (hot-reload pending) |

Every asset derives from `AssetBase { path, debugName, state, lastModifiedTimestamp }`.
