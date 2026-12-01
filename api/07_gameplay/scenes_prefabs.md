# Scenes, Prefabs and Projects

---

## Projects

A game project is a folder under `projects/` with a `krom-project.json` (name, runtime
target, backend, asset root, scene order, project settings such as rendering defaults).
The editor creates and opens projects; CMake picks every project up on configure and
creates one runtime executable per project and backend: `krom_runtime_<name>_<backend>`.

```text
projects/MyGame/
    krom-project.json
    Assets/
        Scenes/       .json scene files
        Scripts/      C++ scripts (.hpp/.cpp)
        Materials/    .mat files from the material editor
        Models/       .glb / .gltf
        ...
    generated/        ScriptBindings.cpp (written by the editor)
```

- **Play** runs the game inside the editor, with the same game loop (`GameSimulation`) as
  the exported game.
- **Export** builds a Release runtime and copies it with the content to
  `<Project>/Build/<config>-<backend>/`. Shaders are precompiled during export
  (`--warmup-shaders` run), so the player's PC needs no shader compiler and no Visual C++
  redistributable.

---

## Scenes

A scene file is the output of `serialization::SceneSerializer`: the editor saves `.json`,
the exported runtime reads `.kscene` — the same format without editor-only components.

Loading from code:

| Wrapper | Script |
|---|---|
| `Krom::LoadScene(path or index)` | `ctx.LoadScene(path or index)` |
| `Krom::LoadSceneAdditive(path)` | `ctx.LoadSceneAdditive(path)` |
| `Krom::LoadSceneAsync` + `IsSceneReady` + `ActivateScene` | — |

The index refers to the project's scene order (1 = first scene). `LoadScene` removes all
non-persistent entities first; `Krom::SetPersistent(e)` keeps an entity across loads.

---

## Prefabs

A prefab stores an entity hierarchy as a reusable recipe: transform, mesh and material
references, bounds, collision, skeleton/animation, scripts with their field values,
physics and audio components.

- In the editor: save a hierarchy as a prefab, drag prefabs into the scene, assign them to
  `KROM_PREFAB` script fields.
- In scripts: `ctx.InstantiatePrefab(path, position, rotation, scale)`, or
  `ctx.SpawnEffect(path, position)` for particle prefabs that remove themselves.

### Engine developers

`engine::addons::prefab`:

```cpp
PrefabAsset BuildPrefabFromWorldEntity(const ecs::World& world, EntityID root,
                                       const std::string& name = {},
                                       const assets::AssetRegistry* registry = nullptr,
                                       const script::ScriptRegistry* scriptRegistry = nullptr);

PrefabInstance InstantiatePrefab(ecs::World& world, const PrefabAsset& prefab,
                                 const PrefabInstantiateOptions& options = {});

std::string SerializePrefabToJson(const PrefabAsset& prefab);
bool DeserializePrefabFromJson(const std::string& json, assets::AssetRegistry& registry,
                               PrefabAsset& outPrefab, std::string* outError = nullptr);
```

`PrefabInstance::entities[i]` corresponds to `PrefabAsset::records[i]`.

---

## Serializing a world yourself

```cpp
serialization::SceneSerializer serializer(world);
serializer.RegisterDefaultHandlers();                       // core components
addons::camera::RegisterCameraSerializationHandlers(serializer);
addons::lighting::RegisterLightingSerializationHandlers(serializer);
addons::mesh_renderer::RegisterMeshRendererSerializationHandlers(serializer);
script::RegisterScriptSerializationHandlers(serializer);
physics::RegisterPhysicsSerializationHandlers(serializer);
const std::string json = serializer.SerializeToJson("Level");
```

Each AddOn registers handlers for its own components; types without a handler are
skipped. Details: [Serialization](../06_advanced/serialization).
