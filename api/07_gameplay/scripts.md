# Scripts

`engine::script::ComponentScript` · `engine::script::IScriptContext` — `addons/script`

Gameplay code in KROM is plain C++: a script is a class derived from `ComponentScript`,
attached to an entity in the editor (or with `Krom::AddScript`). Every callback receives
an `IScriptContext` — the gameplay API. The same scripts run in editor *Play* and in the
exported game.

---

## A first script

```cpp
// Assets/Scripts/Spinner.hpp
#pragma once
#include "krom.h"   // ComponentScript, IScriptContext, Krom::Key, KROM_HIDE / KROM_PREFAB

class Spinner final : public engine::script::ComponentScript
{
public:
    float degreesPerSecond = 90.f;     // public → editable field in the inspector

    void OnUpdate(engine::script::IScriptContext& ctx) override
    {
        ctx.RotateEulerDeg(0.f, degreesPerSecond * ctx.DeltaTime(), 0.f);
    }
};
```

Save the header under the project's `Assets/Scripts`, and the editor lists `Spinner` as a
script you can add to an entity.

> Including `krom.h` for its types (`Krom::Key`, `Krom::Vec3`, …) is fine, but call only
> the `ctx` API in scripts, never `Krom::` functions — scripts are also compiled into the
> editor, which does not link the wrapper implementation.

---

## Callbacks

All callbacks are optional.

| Callback | When |
|---|---|
| `OnStart(ctx)` | once, before the first `OnUpdate` of the script |
| `OnUpdate(ctx)` | every frame |
| `OnFixedUpdate(ctx)` | once per fixed physics step (1/60 s), 0..n times per frame; `ctx.DeltaTime()` is the fixed step; stops at time scale 0 |
| `OnLateUpdate(ctx)` | every frame after physics and animation, before transforms are propagated — the place for cameras that follow something |
| `OnTriggerEnter(ctx, other)` / `OnTriggerExit` | a trigger volume (`OBBComponent::isTrigger`) was entered / left; `other` is the root of the other side |
| `OnCollisionEnter(ctx, other)` / `OnCollisionExit` | physics contact began / ended (delivered in the frame after the step) |
| `OnEvent(ctx, event)` | an event from another script (`SendEvent` / `BroadcastEvent`) |
| `OnDestroy(ctx)` | the entity or script is removed |

Frame order: `OnUpdate` → events → triggers → collisions → `OnFixedUpdate` + physics steps
→ animation → `OnLateUpdate` → transforms → audio, particles → render.

---

## Fields (inspector)

The editor reads the script header as text:

- A class at global scope that derives **directly** from `engine::script::ComponentScript`
  is a script.
- Each **public** variable of type `float`, `int`, `bool`, `engine::math::Vec3`,
  `std::string` or `engine::EntityID` is a field: shown in the inspector and saved with
  the scene and prefabs.
- `KROM_HIDE float cached = 0.f;` keeps a public variable out of the inspector.
- `KROM_PREFAB std::string effect;` makes a string a prefab reference (drag a prefab onto it).
- An `EntityID` field takes an entity from the hierarchy.

Declare one variable per statement and use the type names directly (no aliases). Classes
inside a namespace or deriving from your own base class are not found automatically; for
those, the older marker comments still work:

```cpp
// KROM_SCRIPT(Jumper)
// KROM_FIELD(Jumper, jumpImpulse, Float)
```

---

## The `IScriptContext` API

Every entity parameter is optional: `NULL_ENTITY` (the default) means the script's own
entity.

### Frame and time

| Function | Meaning |
|---|---|
| `DeltaTime()` | scaled frame delta (the fixed step inside `OnFixedUpdate`) |
| `IsFixedStep()` | true inside `OnFixedUpdate` |
| `Time()`, `UnscaledTime()`, `UnscaledDeltaTime()`, `FixedDeltaTime()`, `FrameCount()` | game clock |
| `GetTimeScale()`, `SetTimeScale(s)` | 0 = pause (OnUpdate keeps running with delta 0), 0.5 = slow motion |
| `GetPhysicsInterpolation()`, `SetPhysicsInterpolation(on)` | smooth physics poses between steps |
| `GetEntity()` | the script's entity |

### Entities and components

| Function | Meaning |
|---|---|
| `Get<T>(e)`, `Has<T>(e)`, `Add<T>(e, args...)` | component access |
| `FindEntity(name)`, `FindChild(name, parent)`, `GetRoot(e)` | lookup |
| `InstantiatePrefab(path, pos, rot, scale)` | spawn a prefab |
| `SpawnEffect(prefabPath, pos, rot)` | spawn a particle prefab that removes itself when finished |
| `Destroy(e)` | deferred until all scripts ran |

### Transform

| Function | Meaning |
|---|---|
| `GetPosition` / `SetPosition`, `Translate(delta, Space)` | local position |
| `GetRotation` / `SetRotation`, `SetRotationEulerDeg`, `RotateEulerDeg(..., Space)` | rotation |
| `GetScale` / `SetScale` | scale |
| `Forward()`, `Right()`, `Up()` | direction vectors (forward = −Z) |
| `GetWorldPosition(e)` | world position of this frame |

`Space::Local` or `Space::World` selects the axes for `Translate` / `RotateEulerDeg`.

### Input

| Function | Meaning |
|---|---|
| `KeyDown`, `KeyHit`, `KeyReleased` | keyboard (`Krom::Key::…` / `engine::platform::Key::…`) |
| `MouseButtonDown`, `MouseButtonHit`, `MouseDelta()`, `MouseScroll()` | mouse |
| `Axis(negative, positive)` | −1 / 0 / +1 from two keys, e.g. `Axis(Key::S, Key::W)` |
| `ActionDown(name)`, `ActionHit(name)` | project-wide named input actions (keyboard or gamepad) |

### Queries

| Function | Meaning |
|---|---|
| `Raycast(origin, dir, maxDist, outHit, ignoreSelf)` | against box colliders and mesh bounds; `outHit.entity/distance/position/normal` |
| `OverlapSphere(center, radius)`, `OverlapBox(...)` | entities in a volume (hierarchy roots) |
| `PhysicsRaycast(origin, dir, maxDist, outHit, ignoreSelf)` | exact against physics shapes (rotated boxes, spheres, capsules, characters) |

### Physics and characters

| Function | Meaning |
|---|---|
| `AddForce(force, e)` | continuous force — call it in `OnFixedUpdate` |
| `AddImpulse(impulse, e)` | one-off push (jump, explosion), anywhere |
| `SetVelocity(v, e)`, `GetVelocity(e)` | linear velocity |
| `SetMoveVelocity(v, e)`, `Jump(speed, e)`, `IsGrounded(e)` | character controller |

See [Physics](physics) for why continuous forces belong in `OnFixedUpdate`.

### Scenes

`LoadScene(path or index)`, `LoadSceneAdditive(path)` — executed after all scripts ran.

### Audio

`PlayAudio(e)`, `StopAudio(e)`, `IsAudioPlaying(e)`, `PlayOneShot(path, volume)`,
`PlayOneShotAt(path, position, volume)` — see [Audio](audio).

### Animation

| Function | Meaning |
|---|---|
| `SetAnimationFloat/Int/Bool(name, value, e)`, `SetAnimationTrigger(name, e)`, `ResetAnimationTrigger` | animation controller parameters |
| `CrossFadeAnimation(state, blendSeconds, e)` | blend to a state directly |
| `GetAnimationState(e)`, `IsAnimationState(state, e)`, `IsAnimationInTransition(e)`, `GetAnimationNormalizedTime(e)` | query the controller |

### Particles

`PlayParticles(e)`, `StopParticles(clear, e)`, `BurstParticles(count, e)`,
`EmitParticlesAt(template, position, count)`, `AreParticlesPlaying(e)`,
`GetParticleCount(e)` and per-particle helpers (`SetParticlePosition`, `SetParticleSize`,
`PlayParticleFrames`, …).

### Screen text

```cpp
void OnUpdate(engine::script::IScriptContext& ctx) override
{
    ctx.DrawScreenText("Score: 42", 20.f, 20.f, 32.f, {1.f, 0.9f, 0.2f, 1.f});
}
```

`DrawScreenText(text, x, y, size, color)` draws UTF-8 text over the frame for **this frame
only** (call it every frame). `MeasureScreenText(text, size)`, `GetScreenSize()` help with
layout.

### Materials and post-processing

| Function | Meaning |
|---|---|
| `SetMaterialParameter(name, float/Vec2/Vec3, e)` | set a material-graph *Parameter* node for one entity |
| `SetMaterialUV(e, scale, offset)` | UV transform of the entity's material |
| `SetPostProcessWeight(w, e)`, `GetPostProcessWeight(e)` | weight of a post-process volume (e.g. damage flash) |
| `GetRenderSettings()` | render options (quality, GTAO, SSR, …) for an options menu; may be null |

### Events between scripts

```cpp
// Button: an Entity field 'door' is assigned in the inspector.
ctx.SendEvent(door, "open", /*value*/ 2.f);   // only the door's scripts
ctx.BroadcastEvent("alarm");                   // every script in the scene

// Door:
void OnEvent(engine::script::IScriptContext& ctx, const engine::script::ScriptEvent& e) override
{
    if (e.name == "open")
        openSpeed = e.value;
}
```

`ScriptEvent` carries `name`, `sender`, `target` (`NULL_ENTITY` for broadcasts), `value`,
`vector` and `text`. Events raised while handling an event arrive in the next frame.

### Jobs

`GetJobSystem()` gives the engine's worker pool for heavy computations
(`ParallelFor`, `DispatchReturn`). Never call render or device functions from a job.

---

## Example: a jumping object

```cpp
class Jumper final : public engine::script::ComponentScript
{
public:
    float jumpImpulse = 5.f;

    void OnUpdate(engine::script::IScriptContext& ctx) override
    {
        if (ctx.KeyHit(engine::platform::Key::Space))
            ctx.AddImpulse({0.f, jumpImpulse, 0.f});
    }

    void OnCollisionEnter(engine::script::IScriptContext& ctx, engine::EntityID other) override
    {
        if (ctx.GetVelocity().Length() > 8.f)
            ctx.Destroy();
    }
};
```

---

## Registration

In editor projects the editor generates `generated/ScriptBindings.cpp` with
`KromRegisterGameScripts()` — nothing to do by hand. Without the editor:

```cpp
engine::script::ScriptRegistry& registry = Krom::GetScriptRegistry();
registry.Register<Jumper>("Jumper");
registry.RegisterField<Jumper>("Jumper", "jumpImpulse",
                               engine::script::ScriptFieldType::Float, &Jumper::jumpImpulse);
Krom::AddScript(player, "Jumper");
```

Field types: `Float`, `Int`, `Bool`, `Vec3`, `String`, `Prefab`, `Entity`.
