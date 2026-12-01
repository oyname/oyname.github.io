# Physics

`addons/physics` · Jolt Physics

Rigid bodies, colliders and character controllers, simulated with
[Jolt Physics](https://github.com/jrouwe/JoltPhysics) in fixed steps of 1/60 s. In the
editor you add the components in the inspector; scripts control bodies through the
`IScriptContext`.

Requires `KROM_WITH_PHYSICS=ON` (default). Components and their serialization
(`engine_physics_data`) are always built; only the simulation (`engine_physics`) needs Jolt.

---

## Components

### `RigidBodyComponent`

```cpp
enum class RigidBodyType : uint8_t { Static, Dynamic, Kinematic };

struct RigidBodyComponent
{
    RigidBodyType type = RigidBodyType::Dynamic;
    bool  enabled        = true;    // false: body and its colliders are ignored
    float mass           = 1.f;     // kg, Dynamic only
    float friction       = 0.5f;
    float restitution    = 0.f;     // bounciness
    float linearDamping  = 0.05f;
    float angularDamping = 0.05f;
    float gravityScale   = 1.f;
    bool  lockRotationX = false, lockRotationY = false, lockRotationZ = false;
};
```

| Type | Behavior |
|---|---|
| `Static` | never moves by physics; follows its transform directly |
| `Dynamic` | simulated; a transform set from a script or the editor teleports it |
| `Kinematic` | moved by its transform; pushes dynamic bodies |

### `ColliderComponent` (core)

Any number of shapes on one entity, each in entity-local space:

```cpp
enum class ColliderShapeType : uint8_t { Box, Sphere, Capsule };

struct ColliderShape
{
    ColliderShapeType type = ColliderShapeType::Box;
    Vec3         centerOffset;
    Quat         orientation = Quat::Identity();
    Vec3         halfExtents{0.5f, 0.5f, 0.5f};  // Box
    float        radius = 0.5f;                  // Sphere, Capsule
    float        height = 2.f;                   // Capsule, including both caps
    ColliderAxis axis   = ColliderAxis::Y;        // Capsule
};

struct ColliderComponent { std::vector<ColliderShape> shapes; bool showInEditor = true; };
```

**Trigger volumes** for scripts (`OnTriggerEnter/Exit`) are an `OBBComponent` with
`isTrigger = true`.

### Body rule

The topmost `RigidBodyComponent` of a hierarchy owns every collider shape on its entity
and on its children: together they form one compound body, and only the rigid-body
entity's transform is written by physics. Colliders without a rigid body anywhere in their
hierarchy are static obstacles. A rigid body nested below another one is ignored (with a
warning).

### `CharacterControllerComponent`

For players and NPCs. Walks over ground, slopes and steps, sticks to the floor downhill,
pushes dynamic objects — and never tips over.

```cpp
struct CharacterControllerComponent
{
    bool  enabled      = true;
    float radius       = 0.3f;
    float height       = 1.8f;    // total height including both caps
    float maxSlopeDeg  = 50.f;    // steeper surfaces do not count as ground
    float stepHeight   = 0.4f;    // steps up to this height are climbed
    float mass         = 70.f;    // how strongly dynamic objects are pushed
    float gravityScale = 1.f;
    bool  showInEditor = true;
};
```

- The shape is an upright capsule; the entity origin is at the feet.
- Physics writes only the **position** back; facing stays with your script.
- Colliders in the hierarchy of a character are ignored.

---

## Controlling bodies from scripts

| Function | Use |
|---|---|
| `ctx.AddForce(force)` | continuous force (thrust, wind, buoyancy) — in `OnFixedUpdate` |
| `ctx.AddImpulse(impulse)` | one-off push (jump, explosion) — anywhere |
| `ctx.SetVelocity(v)` / `ctx.GetVelocity()` | direct velocity control |
| `ctx.SetMoveVelocity(v)`, `ctx.Jump(speed)`, `ctx.IsGrounded()` | character controller |
| `ctx.PhysicsRaycast(...)` | exact ray against all physics shapes |

### Forces and the frame rate

Frames and physics steps do not line up (at 144 FPS most frames have no step, at 30 FPS
each frame has two). Therefore:

- **Continuous forces** belong in `OnFixedUpdate`; there `AddForce` acts over exactly one step.
- Outside `OnFixedUpdate`, `AddForce` is applied as the impulse `force × DeltaTime()`, so
  the total per second is the same at every frame rate.
- **One-off pushes** are impulses: `AddImpulse`.

```cpp
void OnFixedUpdate(engine::script::IScriptContext& ctx) override
{
    if (ctx.KeyDown(Krom::Key::Space))
        ctx.AddForce({0.f, thrust, 0.f});   // newtons, over this 1/60 s step
}
```

### Moving script-controlled bodies

Move a dynamic body with `SetVelocity` / `AddForce`, **not** with `SetPosition` /
`Translate`: setting the position every frame teleports it into obstacles, and the solver
pushing it back out shows up as jitter. For something that flies, use a dynamic body with
`gravityScale = 0` and locked rotation axes.

### Character example

```cpp
void OnUpdate(engine::script::IScriptContext& ctx) override
{
    const engine::math::Vec3 input{ ctx.Axis(Krom::Key::A, Krom::Key::D), 0.f,
                                    -ctx.Axis(Krom::Key::S, Krom::Key::W) };
    ctx.SetMoveVelocity(ctx.GetRotation().Rotate(input) * 4.f);   // m/s, Y ignored
    if (ctx.KeyHit(Krom::Key::Space) && ctx.IsGrounded())
        ctx.Jump(5.f);
}
```

---

## Collisions

```cpp
void OnCollisionEnter(engine::script::IScriptContext& ctx, engine::EntityID other) override { }
void OnCollisionExit (engine::script::IScriptContext& ctx, engine::EntityID other) override { }
```

One enter and one exit per body pair (also for compound bodies), delivered in the frame
after the physics step. Resting bodies do not produce spurious exit events.

---

## Interpolation

Physics runs at 60 Hz. With interpolation on (default), the displayed pose is blended
between the last two steps, so bodies move smoothly on monitors above 60 Hz — at the cost
of up to one step (16.7 ms) of delay. `OnFixedUpdate` always sees the true pose,
`OnUpdate` the interpolated one. Switch it with `ctx.SetPhysicsInterpolation(on)` or
`Krom::SetPhysicsInterpolation(on)`.

---

## Engine developers: `physics::PhysicsWorld`

`addons/physics/PhysicsWorld.hpp` — what `GameSimulation` drives for you:

```cpp
physics::PhysicsWorld physicsWorld;
physicsWorld.Initialize();                 // PhysicsSettings: gravity, fixedTimeStep, maxSubSteps, maxBodies, workerThreads

physicsWorld.Update(world, dt);            // simple form: Sync + Step + WriteBack

// or the runtime's form with OnFixedUpdate between steps:
physicsWorld.Sync(world);
// per due step: WriteBack(world) → scripts' OnFixedUpdate → Sync(world) → StepFixed(remaining)
physicsWorld.WriteBack(world, alpha);      // alpha < 1: interpolated pose

std::vector<physics::CollisionEvent> events = physicsWorld.TakeCollisionEvents();
physicsWorld.Reset();                      // scene change
```

Commands: `AddForce`, `AddImpulse`, `SetLinearVelocity`, `GetLinearVelocity`,
`GetBodyPose`, `Raycast`, and for characters `SetCharacterMove`, `CharacterJump`,
`IsCharacterGrounded`. Serialization: `physics::RegisterPhysicsSerializationHandlers` /
`RegisterPhysicsDeserializationHandlers`.
