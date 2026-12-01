# Render Features

The renderer only draws what registered **features** describe. Each feature is an AddOn
with a factory function; register them on the `RenderSystem` **before**
`PlatformRenderLoop::Initialize` (see [Render Loop](render_loop)). The `krom.h` wrapper
registers the full set.

---

## Overview

| Factory | Namespace | What it adds |
|---|---|---|
| `CreateMeshRendererFeature()` | `engine::addons::mesh_renderer` | extracts `MeshComponent` + `MaterialComponent` into draw proxies |
| `CreateLightingFeature()` | `engine::addons::lighting` | extracts `LightComponent`s |
| `CreateForwardFeature(config)` | `engine::renderer::addons::forward` | the render pipeline: Forward / Forward+, sky, bloom, auto exposure, tonemap, MSAA, FXAA/SMAA |
| `CreateShadowFeature(config)` | `engine::addons::shadow` | cached shadow maps: CSM for the sun, cube/spot views for local lights |
| `CreateGtaoFeature(&res)` | `engine::renderer::addons::gtao` | ground-truth ambient occlusion (ambient term only) |
| `CreateContactShadowFeature(&res)` | `engine::renderer::addons::contact_shadow` | screen-space contact shadows of the main directional light |
| `CreateSsrFeature(&res)` | `engine::renderer::addons::ssr` | screen-space reflections |
| `CreateProbeFeature(&runtime)` | `engine::addons::probes` | baked local reflection probes (box-projected) |
| `CreateSurfaceCacheFeature(&res)` | `engine::renderer::addons::surface_cache` | global illumination (surface cache + screen probes) |
| `CreateOutlineFeature(getSelected, shouldOutline)` | `engine::renderer::addons::outline` | selection outline (editor) |
| `CreateEditorFeature(callbacks)` | `engine::renderer::addons::editor` | the ImGui editor |

Factories with an `out` parameter (`&res`) hand back shared GPU resources whose settings can
be changed at runtime.

---

## Forward pipeline

```cpp
renderer::addons::forward::ForwardFeatureConfig cfg{};
cfg.mode            = renderer::addons::forward::ForwardRendererMode::ForwardPlus;  // tiled lights
cfg.enableBloom     = true;          // default false
cfg.bloomThreshold  = 1.0f;
cfg.bloomIntensity  = 0.08f;
cfg.enableEnvironmentBackground = true;   // sky / HDR as background
rs.RegisterFeature(renderer::addons::forward::CreateForwardFeature(cfg));
```

Shared settings objects (owner keeps a `std::shared_ptr`, the pipeline reads them every
frame): `tonemapSettings` (operator, exposure, auto exposure), `autoExposureStatus`,
`msaaSettings`, `postAASettings` (FXAA / SMAA), `shadingSettings` (BRDF options).

The tonemap pass needs a default tonemap material:
`rs.SetDefaultTonemapMaterial(mat, materials)`. Auto exposure and post-AA run only with
this built-in tonemap pass.

---

## Shadows

```cpp
addons::shadow::ShadowFeatureConfig sc{};
sc.maxShadowLights          = 16u;
sc.maxShadowViews           = 64u;
sc.maxShadowAtlasResolution = 6144u;
sc.quality = sharedQuality;   // optional shared ShadowQualitySettings (resolution, filter)
rs.RegisterFeature(addons::shadow::CreateShadowFeature(sc));
```

Shadow maps live in one atlas per view and are **cached**: a tile is only re-rendered when
its signature (light, casters, view) changes, and sun cascades scroll with the camera.
Lights opt in with `LightComponent::castShadows`; `ShadowSettings` on the light holds
per-light options (e.g. `contactShadows`). Filters: none, PCF 3×3/5×5/7×7, Poisson, PCSS.

---

## GTAO, contact shadows, SSR

```cpp
std::shared_ptr<renderer::addons::gtao::GtaoGpuResources> gtao;
rs.RegisterFeature(renderer::addons::gtao::CreateGtaoFeature(&gtao));

std::shared_ptr<renderer::addons::contact_shadow::ContactShadowGpuResources> contact;
rs.RegisterFeature(renderer::addons::contact_shadow::CreateContactShadowFeature(&contact));

std::shared_ptr<renderer::addons::ssr::SsrGpuResources> ssr;
rs.RegisterFeature(renderer::addons::ssr::CreateSsrFeature(&ssr));
```

- **GTAO** affects only ambient lighting and requests the depth prepass
  (`RenderView::enableDepthPrepass` on main views). Per view: `enableAmbientOcclusion`.
- **Contact shadows** apply to the first shadow-casting directional light with
  `ShadowSettings::contactShadows` on.
- **SSR** reads an extra render target written by the opaque pass. Per view:
  `enableScreenSpaceReflections`. Where SSR has no hit, probes/IBL take over.

---

## Reflection probes

`CreateProbeFeature(&runtime)` plus `RegisterProbeComponents`. A
`ReflectionProbeComponent` defines a box; its bake (editor button or
`Krom::BakeReflectionProbe`) is stored as `.kprobe`. Inside the box the probe replaces the
global IBL with box-projected reflections; probes blend at their edges.

---

## Global illumination

`CreateSurfaceCacheFeature(&res)` adds dynamic diffuse GI in the style of Unreal's Lumen:
a surface cache of the scene's materials, lit every frame, gathered through screen probes
with temporal accumulation.

---

## Post-processing

Bloom, auto exposure, tonemapping, color grading and anti-aliasing are stages of the
forward pipeline — there is no separate "post-process pass" API. Per-scene values come
from the scene settings; **post-process volumes** (`RegisterPostProcessComponents`) change
them inside an area, blended by the hosts each frame.

---

## Frame parameter slots

Features that need a few per-frame shader values claim a slot range in the shared
`featureParams` area of the frame constants (9 slots × 16 bytes) with
`RegisterFrameParameterBlock`. Slots in use: 0 GTAO, 1 probes, 2 forward shading, 3–4
contact shadows, 5–6 shadow filter, 7 SSR, 8 surface cache. See
[Custom AddOns](../06_advanced/custom_addons).
