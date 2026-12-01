# Hierarchy

`engine::ParentComponent` · `engine::ChildrenComponent`

Scene hierarchies are expressed through two components. `ParentComponent` points upward to a parent entity. `ChildrenComponent` holds the list of direct children. Both are managed by `Scene` — add and remove hierarchy links through `Scene`, not by writing to the components directly.

---

## Setting a parent

```cpp
Scene scene(world);

EntityID parent = scene.CreateEntity("Vehicle");
EntityID wheel  = scene.CreateEntity("WheelFL");

scene.SetParent(wheel, parent);
```

After `SetParent`, `wheel` receives a `ParentComponent` pointing to `parent`, and `parent` receives or updates a `ChildrenComponent` containing `wheel`.

Both entities must be alive and different (checked with asserts in debug builds).
`SetParent` keeps the child's **world** transform: it propagates transforms first and then
recomputes the child's local position, rotation and scale relative to the new parent, so
the child does not jump. Setting a parent that would create a cycle (the new parent is a
descendant of the child) is refused with an error log.

---

## Removing a parent link

```cpp
scene.DetachFromParent(wheel);
```

Both `ParentComponent` on the child and the entry in `ChildrenComponent` on the parent are removed. The child becomes a root entity.

---

## Reading hierarchy data

```cpp
const auto* p = world.Get<ParentComponent>(wheel);
if (p && world.IsAlive(p->parent)) {
    // wheel has a live parent
}

const auto* children = world.Get<ChildrenComponent>(parent);
if (children) {
    for (EntityID child : children->children) {
        // ...
    }
}
```

---

## Root entities

`Scene` tracks which entities have no parent:

```cpp
const std::vector<EntityID>& roots = scene.GetRoots();
```

Root entities are the starting points of the transform propagation pass. Every entity reachable from a root by following `ChildrenComponent` will have its `WorldTransformComponent` updated.

---

## Transform propagation and hierarchy

`TransformSystem` performs a breadth-first traversal. The sorted propagation list is rebuilt automatically when the hierarchy changes (detected via `world.StructureVersion()`).

Children always inherit the world matrix of their parent. If a parent's transform is not dirty, the subtree below it is skipped.

---

## Destroying a hierarchy

`Scene::DestroyEntity` destroys the **whole subtree**: it destroys all children first
(recursively), removes the entity from its parent's `ChildrenComponent` and from the root
list, and then destroys the entity itself.

```cpp
scene.DestroyEntity(parent);   // parent and every descendant are gone
```

To keep a child, detach it first:

```cpp
scene.DetachFromParent(wheel);
scene.DestroyEntity(vehicle);  // wheel survives as a root entity
```

`World::DestroyEntity` (without `Scene`) destroys only the one entity and does **not**
update the hierarchy components of its parent or children — prefer the `Scene` helper for
anything that is part of a hierarchy.

---

## Finding entities by name

```cpp
EntityID found = scene.FindByName("WheelFL");
if (world.IsAlive(found)) {
    // found it
}
```

`FindByName` scans all entities with a `NameComponent`. It returns `NULL_ENTITY` when no match is found.
