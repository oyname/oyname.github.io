# Mesh

`engine::assets::MeshAsset` · `engine::MeshHandle`

Mesh assets hold CPU-side vertex and index data organized into submeshes. Each submesh
maps to one material slot. The GPU representation is a separate vertex/index buffer pair
managed by the renderer.

---

## Loading a mesh

```cpp
pipeline.RegisterMeshImporter(std::make_unique<addons::gltf::GltfImporter>());

MeshHandle handle = pipeline.LoadMesh("models/crate.glb");
```

After loading, the CPU data is in the registry. Upload it before rendering:

```cpp
pipeline.UploadPendingGpuAssets();
```

With `krom.h`, `Krom::CreateEntityFromAsset("models/crate.glb")` loads the file and builds
the entity hierarchy (meshes, materials, skeleton) in one call.

---

## Accessing CPU data

```cpp
const assets::MeshAsset* asset = registry.meshes.Get(handle);
if (!asset) return;

for (const auto& sub : asset->submeshes) {
    // sub.positions    — 3 floats per vertex: x, y, z
    // sub.normals      — 3 floats per vertex
    // sub.tangents     — 4 floats per vertex: xyz = tangent, w = handedness
    // sub.uvs          — 2 floats per vertex: u, v
    // sub.colors       — 4 floats per vertex (RGBA), may be empty
    // sub.boneWeights  — 4 floats per vertex, sum = 1 (skinned meshes)
    // sub.boneIndices  — 4 uint32 per vertex (index into the bone palette)
    // sub.indices      — uint32_t triangle list
    // sub.materialIndex
}

asset->materialHandles   // index == SubMeshData::materialIndex
asset->HasSkinning()     // any submesh with bone weights and indices
```

The registry keeps one store per asset type: `registry.meshes`, `registry.textures`,
`registry.shaders`, `registry.materials`, `registry.skeletons`.

---

## Bounds

```cpp
math::Vec3 bmin, bmax;
asset->ComputeBounds(bmin, bmax);

math::Vec3 center  = (bmin + bmax) * 0.5f;
math::Vec3 extents = (bmax - bmin) * 0.5f;
```

`ComputeBounds` scans all vertex positions across all submeshes (the result is cached).
It can be written directly into a `BoundsComponent`:

```cpp
auto& b = world.Add<BoundsComponent>(entity);
b.centerLocal  = center;
b.extentsLocal = extents;
```

Entities created through the mesh pipeline get their bounds automatically.

---

## Attaching a mesh to an entity

```cpp
world.Add<MeshComponent>(entity, MeshComponent{handle});
world.Add<MaterialComponent>(entity, MaterialComponent{matHandle});
world.Add<BoundsComponent>(entity);
```

The renderer reads `MeshComponent::mesh`, resolves one material per submesh
(`MaterialComponent` slot overrides → `MeshAsset::materialHandles` → entity material) and
looks up the GPU buffers during draw list construction. `MeshComponent` also carries
`visible`, `castShadows`, `receiveShadows`, `layerMask` and `meshAssetPath`
(`"model.glb#mesh/<i>"` for scene files).

---

## Supported formats

| Source | How |
|---|---|
| `.gltf` / `.glb` | `GltfImporter` (ships with the engine) |
| `.kmesh` | engine cache written after an import; loaded directly |
| anything else | register your own `IAssetImporter` |
| procedural | `Krom::CreateMesh` + `CreateSurface` + `AddVertex` / `AddTriangle`, or fill `SubMeshData` yourself |

The submesh data layout is always flat float arrays:

- positions: packed `float[3]` per vertex
- normals: packed `float[3]` per vertex (missing normals are generated unless
  `generateMissingNormals = false`)
- tangents: packed `float[4]` per vertex — `xyz` tangent + `w` handedness (may be empty)
- UVs: packed `float[2]` per vertex (may be empty)
- indices: `uint32_t` triangle list

---

## Asset state

```cpp
asset->state               // AssetState::Loaded, ::Failed, etc.
asset->path                // original file path
asset->gpuStatus.uploaded  // true once GPU buffers are ready
asset->gpuStatus.dirty     // true after hot-reload, before re-upload
asset->geometryRevision    // increments when the geometry changes
```
