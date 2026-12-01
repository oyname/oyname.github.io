# Render Loop

`engine::renderer::PlatformRenderLoop` · `engine::renderer::RenderSystem` · `engine::renderer::RenderView`

The direct engine path: you own the ECS world, register components and render features,
and call `Tick` once per frame. (The `krom.h` wrapper does all of this for you.)

---

## Minimal setup

```cpp
using namespace engine;

// 1. Component metas — the renderer only sees what is registered here.
ecs::ComponentMetaRegistry registry;
RegisterCoreComponents(registry);
RegisterMeshRendererComponents(registry);
RegisterCameraComponents(registry);
RegisterLightingComponents(registry);

// 2. Render features — before Initialize. RegisterFeature returns false if rejected.
renderer::PlatformRenderLoop loop;
renderer::RenderSystem& rs = loop.GetRenderSystem();
rs.RegisterFeature(addons::mesh_renderer::CreateMeshRendererFeature());
rs.RegisterFeature(addons::lighting::CreateLightingFeature());
rs.RegisterFeature(renderer::addons::forward::CreateForwardFeature());

// 3. Platform, then the loop (creates window, device, swapchain).
platform::win32::Win32Platform platform;
if (!platform.Initialize())
    return;

platform::WindowDesc windowDesc{};
windowDesc.title = "KROM";
if (!loop.Initialize(renderer::DeviceFactory::BackendType::DirectX11, platform, windowDesc))
    return;   // optional 4th/5th args: events::EventBus*, IDevice::DeviceDesc

// 4. World, scene, materials, timing.
ecs::World               world(registry);
Scene                    scene(world);
renderer::MaterialSystem materials;
platform::StdTiming      timing;

// 5. A view (by hand here; or built from a camera entity, see below).
renderer::RenderView view{};
view.view           = math::Mat4::LookAtRH({0, 1, -5}, {0, 0, 0}, math::Vec3::Up());
view.projection     = math::Mat4::PerspectiveFovRH(60.f * math::DEG_TO_RAD, 16.f / 9.f, 0.1f, 100.f);
view.cameraPosition = {0, 1, -5};
view.cameraForward  = {0, 0, 1};

// Optional: game-side systems once per frame, after events, before rendering.
loop.SetPreRenderCallback([&](float dt) { scene.PropagateTransforms(); });

while (!loop.ShouldExit())
{
    if (!loop.Tick(world, materials, view, timing))
        break;   // window closed or frame failed
}

loop.Shutdown();
platform.Shutdown();
```

You still need meshes and materials (see [Asset Pipeline](../05_assets/pipeline) and
[Material](material)) and, for the tonemap pass, a default tonemap material:
`rs.SetDefaultTonemapMaterial(tonemapMaterial, materials)`.

---

## `PlatformRenderLoop`

| Member | Meaning |
|---|---|
| `Initialize(backend, platform, windowDesc, eventBus, deviceDesc)` | creates window, device, swapchain; the platform must be initialized |
| `Tick(world, materials, view, timing, callbacks = {})` | pumps events, runs the pre-render callback, renders one frame |
| `Tick(..., callbacks, offscreenRequests)` | the same plus render-to-texture requests |
| `SetPreRenderCallback(fn(dt))` | game systems (animation, physics, AI) |
| `ShouldExit()` | window closed |
| `GetWindow()`, `GetInput()`, `GetRenderSystem()` | access |
| `Shutdown()` | tears the renderer down (not the platform) |

`Tick` returns `false` when the window was closed (nothing is rendered in that call), when
the frame could not be rendered, or when platform/window/input are missing.

---

## `RenderSystem`

| Member | Meaning |
|---|---|
| `RegisterFeature(feature)` | before `Initialize` only |
| `SetJobSystem(jobs)` | lend a worker pool (before `Initialize`); without one, jobs run on the calling thread |
| `SetAssetRegistry(registry)` | lets shaders and environments resolve assets |
| `SetDefaultTonemapMaterial(mat, materials)` | material of the built-in tonemap pass |
| `CreateEnvironment`, `SetActiveEnvironment`, `DestroyEnvironment`, `SetEnvironmentCacheDirectory` | IBL (see [IBL](ibl)) |
| `GetStats()` | per-frame statistics |
| `SetGpuPassTimingEnabled(on)`, `GetGpuPassTimings()` | GPU time per render pass |
| `GetDevice()`, `GetSwapchain()`, `GetShaderRuntime()`, `GetFeatureRegistry()` | access |
| `HandleResize(w, h)` | called by the loop on window resize |

---

## `RenderView`

The per-frame description of one view — a plain value type.

| Field | Default | Meaning |
|---|---|---|
| `view`, `projection` | identity | camera matrices |
| `cameraPosition`, `cameraForward` | origin, +Z | camera |
| `ambientColor`, `ambientIntensity` | `0.03`, `1` | ambient term |
| `nearPlane`, `farPlane` | `0.1`, `1000` | clip planes |
| `visibilityLayerMask` | `LAYER_ALL` | which mesh layers are drawn |
| `lightLayerMask`, `lightLayerExcludeMask` | all except editor preview / none | which lights apply |
| `backgroundMode`, `clearColor` | clear color, dark grey | background |
| `enableBloom`, `enableShadows`, `enableAmbientOcclusion`, `enableScreenSpaceReflections`, `enableSelectionOutline` | `true` | per-view toggles — only effective if the feature is registered |
| `enableDepthPrepass` | `false` | main views opt in; runs only if an AddOn needs it (e.g. GTAO) |
| `sceneOutputRT`, `sceneOutputTex`, `sceneOutputWidth/Height` | invalid | render the scene into this target (editor viewport) |
| `debugFlags` | `0` | debug views |

### From a camera entity

```cpp
// Entity with TransformComponent, WorldTransformComponent, CameraComponent{isMainCamera=true}
if (!addons::camera::BuildPrimaryRenderView(world, width, height, view))
    { /* no usable camera */ }
// or a specific camera:
addons::camera::BuildRenderViewFromCamera(world, cameraEntity, width, height, view);
```

An optional `CameraBuildOptions` sets ambient color and intensity.

---

## Offscreen rendering

```cpp
renderer::OffscreenRenderRequest req{};
req.view = &previewView;
req.outputRT = previewRT;           // from IDevice::CreateRenderTarget
req.viewportWidth = 512u; req.viewportHeight = 512u;

const renderer::OffscreenRenderRequest requests[] = { req };
loop.Tick(world, materials, mainView, timing, callbacks, requests);
```

Each request renders the world from its own `RenderView` into its target in the same frame.

---

## What happens inside `Tick`

```text
PumpEvents → pre-render callback →
RenderFrameOrchestrator:
  extraction → frame constants → shader/material requests → queues → uploads
  → commits → frame graph (cached per view) → execution → present
```

Every step reports a status; `RenderFrameExecutionState::FirstFailure()` names the step
that stopped a frame. The architecture behind it is described in the
[Architecture](https://oyname.github.io/architecture.html) document.
