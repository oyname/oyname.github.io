# Bounds

`engine::BoundsComponent`

Axis-aligned bounding boxes in both local and world space. Used by the renderer for frustum culling and by physics queries for broadphase tests.

---

## BoundsComponent

```cpp
struct BoundsComponent {
    Vec3  centerLocal  { 0.f, 0.f, 0.f };
    Vec3  extentsLocal { 1.f, 1.f, 1.f };
    Vec3  centerWorld  { 0.f, 0.f, 0.f };
    Vec3  extentsWorld { 1.f, 1.f, 1.f };
    float boundingSphere          = 1.f;
    uint32_t lastTransformVersion = 0u;
    bool  localDirty              = true;
};
```

`centerLocal` and `extentsLocal` describe the AABB in object space. `centerWorld` and `extentsWorld` are computed from those values and the entity's `WorldTransformComponent`. `boundingSphere` is the radius of the bounding sphere in world space.

---

## BoundsSystem

`engine::BoundsSystem` — `scene/BoundsSystem.hpp`

Updates `centerWorld`, `extentsWorld`, and `boundingSphere` from each entity's local
bounds (`centerLocal` / `extentsLocal`) and its `WorldTransformComponent`.

```cpp
BoundsSystem bounds;
bounds.Update(world);                 // single-threaded
// or, to parallelize across workers:
bounds.Update(world, jobSystem);      // BoundsSystem::Update(World&, jobs::JobSystem&)
```

Must be called after `TransformSystem::Update()`, since the world AABB is derived from
the up-to-date `WorldTransformComponent`. The local bounds themselves come from
`BoundsComponent` (set from mesh data when the asset is loaded).

---

## Update order

```cpp
transformSystem.Update(world);
boundsSystem.Update(world);                 // reads WorldTransformComponent
loop.Tick(world, materials, view, timing);  // extraction reads BoundsComponent world values
```

---

## Single-entity update

```cpp
BoundsSystem::ComputeBoundsForEntity(world, entity);
```

Useful after a `SetParent` call or when only a subset of entities need their bounds refreshed outside the full system pass.

To get the world AABB as `Update()` would write it *now* — even before the next
`TransformSystem` pass — use `BoundsSystem::ComputeCurrentWorldBounds(world, entity, …)`.
It walks the current local transforms of the parent chain.

---

## Reading bounds in game code

```cpp
const auto* b = world.Get<BoundsComponent>(entity);
if (b) {
    Vec3 min = b->centerWorld - b->extentsWorld;
    Vec3 max = b->centerWorld + b->extentsWorld;
    float radius = b->boundingSphere;
}
```

---

## Notes

- Local extents default to `(1, 1, 1)`. Set them manually if no mesh is attached or before the asset is loaded.
- `BoundsSystem` uses a conservative OBB-to-AABB approximation when transforming. The world AABB may be larger than the tightest fit when the entity is rotated.
- Meshes loaded through the asset pipeline get a `BoundsComponent` automatically, and its
  local extents are filled from the mesh. Without a `BoundsComponent` the mesh renderer
  falls back to a point at the entity origin with radius 0, which gives wrong culling —
  always add one to renderable entities you build by hand.
