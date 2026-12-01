# Quick Start – the `krom.h` Wrapper

`include/krom.h` · namespace `Krom`

The wrapper sets up everything the direct engine path asks you to do by hand: platform,
window, device, component registration, the full render feature set (Forward+, cached
shadow maps, GTAO, contact shadows, SSR, reflection probes, IBL, post-processing), the
job system, audio and physics, and the game loop. Entities are plain `engine::EntityID`
values (`LPENTITY`).

The samples in `examples/` (`minimal_window`, `textured_cube`, `ibl_sphere`,
`load_3d_model`, `reflection_probe`, …) are all written against this API.

---

## A spinning, textured cube

```cpp
#include "krom.h"

int main()
{
    Krom::SetAssetRoot("assets");

    // Backend: Krom::Renderer::DX11 or Krom::Renderer::Vulkan
    if (!Krom::Graphics(Krom::Renderer::DX11, 1280, 720, "Hello KROM"))
        return 1;

    LPENTITY camera = Krom::CreateCamera("MainCamera", {0.f, 0.5f, 4.f}, 60.f, true);
    Krom::SetRotationEulerDeg(camera, -10.f, 0.f, 0.f);

    Krom::CreateDirectionalLight();               // "Sun" with sensible defaults

    LPENTITY model = Krom::CreateEntityFromAsset("models/crate.glb");
    Krom::SetPBR(model, Krom::PBR{
        .color     = Krom::Texture("textures/crate.png"),
        .roughness = 0.6f,
    });

    float yaw = 0.f;
    return Krom::Run([&](float dt)
    {
        yaw += 45.f * dt;
        Krom::SetRotationEulerDeg(model, 0.f, yaw, 0.f);

        if (Krom::KeyHit(Krom::Key::Escape))
            Krom::Quit();
    });
}
```

`Krom::Run(fn)` calls `fn(dt)` once per frame (dt in seconds) until the window closes or
`Krom::Quit()` is called, then shuts everything down and returns the exit code.

---

## Frequently used functions

| Area | Functions |
|---|---|
| Startup | `SetAssetRoot`, `Graphics(backend, w, h, title)` or `Graphics(GraphicsConfig)`, `IsRendererAvailable`, `DefaultRenderer` |
| Loop | `Run()`, `Run(fn)`, `OnInit`, `OnUpdate`, `Quit`, `AppRunning` |
| Input | `KeyDown`, `KeyHit`, `MouseButtonDown`, `MouseDeltaX/Y`, `MouseScrollDelta` |
| Entities | `CreateEntity`, `DestroyEntity`, `FindEntity`, `SetName`, `SetParent`, `SetVisible`, `SetActive` |
| Transform | `SetPosition`, `SetRotationEulerDeg`, `SetScale`, `MoveEntity`, `TurnEntity`, `LookAt` |
| Scene objects | `CreateCamera`, `CreateDirectionalLight`, `CreatePointLight`, `CreateSpotLight`, `CreateEntityFromAsset` |
| Meshes by hand | `CreateMesh`, `CreateSurface`, `AddVertex`, `AddTriangle` |
| Materials | `SetPBR`, `LoadMaterial`, `SetMaterial`, `SetTexture`, `CreateLitMaterial` |
| Environment | `CreateEnvironmentFromHDR(path, intensity, enableIBL)`, `SetActiveEnvironment` |
| Render settings | `SetQualityLevel`, `SetShadowQuality`, `SetTonemapping`, `SetColorGrading`, `SetMsaa`, `SetPostAA`, `SetGtaoEnabled`, `SetSsrEnabled`, `SetContactShadowsEnabled` |
| Projects & scenes | `LoadProject`, `LoadScene(path or index)`, `LoadSceneAdditive`, `LoadSceneAsync` + `IsSceneReady` + `ActivateScene`, `GetSceneCount` |
| Time | `SetTimeScale`, `GetTimeScale`, `SetPhysicsInterpolation` |
| Custom ECS | `RegisterComponent`, `AddComponent`, `RemoveComponent`, `RegisterSystem` |

`GraphicsConfig` exposes the startup options (backend, size, title, debug layer, Forward+,
GTAO, contact shadows, shadow limits, audio device, …).

---

## Running a project made in the editor

```cpp
int main()
{
    if (!Krom::LoadProject("projects/MyGame/krom-project.json"))
        return 1;
    // ... Graphics(...) with the project's settings, then:
    Krom::LoadScene(1);      // first scene of the project's scene order
    return Krom::Run();
}
```

You rarely write this yourself: CMake creates one runtime executable per project and
backend (`krom_runtime_<name>_<backend>`), and the editor's *Export* builds and packages it.
Gameplay code lives in scripts (see [Scripts](../07_gameplay/scripts)).

> Scripts must use their `IScriptContext`, never `Krom::` functions: project scripts are
> also compiled into the editor, which does not link the `krom.h` implementation.
