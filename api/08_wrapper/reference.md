# `krom.h` Reference

`include/krom.h` · namespace `Krom` · library `engine_krom_wrapper_win32` / `engine_krom_wrapper_glfw`

Every function of the wrapper, grouped by topic. Start with [Quick Start](quick_start)
if you have not used the wrapper before.

> **Scripts are different.** Inside a script (`ComponentScript`) use the `IScriptContext`
> (`ctx.SetPosition`, `ctx.KeyHit`, …), never `Krom::` functions: project scripts are also
> compiled into the editor, which does not link the wrapper. See [Scripts](../07_gameplay/scripts).

---

## Types

| Type | Meaning |
|---|---|
| `LPENTITY` | `engine::EntityID`; `NULL_LPENTITY` = none |
| `LPMESH` / `LPMATERIAL` / `LPTEXTURE` | `MeshHandle` / `MaterialHandle` / `TextureHandle`; `NULL_MESH`, `NULL_MATERIAL`, `NULL_TEXTURE` |
| `LPSURFACE` | a surface of a procedural mesh (`CreateSurface`); `NULL_SURFACE` |
| `LPSCENE` | a loaded scene (also async); `NULL_SCENE` |
| `Krom::Vec2/Vec3/Vec4/Quat` | the engine math types |
| `Krom::Key`, `Krom::MouseButton` | the platform input enums |

Functions that take an entity return `false` (or a neutral value) for a dead or invalid
entity and log nothing fatal.

---

## Startup and main loop

```cpp
void SetAssetRoot(const std::filesystem::path& path);   // also places the shader cache next to it
const std::filesystem::path& GetAssetRoot();
void SetShaderCacheDir(const std::filesystem::path& path);   // optional override

int  DefaultRenderer() noexcept;
const char* RendererName(int backend) noexcept;
bool IsRendererAvailable(int backend);
std::vector<AdapterInfo> EnumerateAdapters(int backend);     // before Graphics()

void SetConfig(const GraphicsConfig& config);
bool Graphics(const GraphicsConfig& config);
bool Graphics(int backend, int width, int height, const char* title = "KROM",
              float clearR = 0.05f, float clearG = 0.05f, float clearB = 0.05f,
              bool resizable = true);
bool Graphics(int width, int height, const char* title = "KROM", ...);   // default backend

void OnInit(InitFn fn);      // bool(): called once before the first frame; false aborts
void OnUpdate(TickFn fn);    // void(float dt): called every frame
int  Run();                  // runs OnInit/OnUpdate until the window closes or Quit()
int  Run(TickFn fn);         // same, with fn as the per-frame callback
void Quit();
bool AppRunning();
void Shutdown();             // Run() calls it; for custom loops
```

Backends: `Krom::Renderer::DX11`, `Krom::Renderer::Vulkan` (`DX12` is reserved and not
available).

### `GraphicsConfig`

| Field | Default | Meaning |
|---|---|---|
| `backend` | `Renderer::Vulkan` | backend to use |
| `width`, `height` | `1280`, `720` | window size (`useSystemResolution = true`: monitor resolution) |
| `title` | `"KROM"` | window title (also names the player's settings folder) |
| `windowMode` | `Windowed` | `Windowed`, `Maximized`, `BorderlessWindowed`, `Fullscreen` |
| `resizable`, `visible` | `true`, `true` | `visible = false` for hidden runs (shader warm-up) |
| `vsync` | `false` | present synchronization |
| `enableDebugLayer` | `false` | backend validation |
| `enableForwardPlus` | `true` | tiled Forward+ lighting |
| `enableGtao` | `true` | ambient occlusion feature |
| `enableContactShadows` | `true` | contact shadows of the main directional light |
| `maxShadowLights`, `maxShadowViews` | `16`, `64` | shadow limits |
| `audioDevice` | `true` | `false` runs audio without output |
| `clearColor` | dark grey | background without sky |
| `ambientColor`, `ambientIntensity` | `{0.02,0.02,0.03}`, `1` | ambient term |

---

## Input

```cpp
bool  KeyDown(Key key);            // held
bool  KeyHit(Key key);             // pressed this frame
bool  MouseButtonDown(MouseButton button);
int   MouseDeltaX();
int   MouseDeltaY();
float MouseScrollDelta();
```

---

## Entities and hierarchy

```cpp
LPENTITY    CreateEntity(const char* name = nullptr);
bool        IsAlive(LPENTITY entity);
bool        DestroyEntity(LPENTITY entity);
bool        SetName(LPENTITY entity, const char* name);
const char* GetName(LPENTITY entity);
LPENTITY    FindEntity(const char* name);              // first match in the world
LPENTITY    FindChild(LPENTITY root, const char* name);
int         CountChildren(LPENTITY entity);
LPENTITY    GetChild(LPENTITY entity, int index);

bool SetParent(LPENTITY child, LPENTITY parent, bool keepWorldTransform = true);
bool Detach(LPENTITY child, bool keepWorldTransform = true);

bool SetVisible(LPENTITY entity, bool visible, bool recursive = true);  // rendering only
bool SetActive (LPENTITY entity, bool active,  bool recursive = true);  // rendering and systems
```

---

## Transform

```cpp
bool SetPosition(LPENTITY e, const Vec3& position);
bool SetPosition(LPENTITY e, float x, float y, float z);
bool SetRotationEulerDeg(LPENTITY e, float pitch, float yaw, float roll);
Vec3 GetRotationEulerDeg(LPENTITY e);     // world rotation, (pitch, yaw, roll)
bool SetScale(LPENTITY e, const Vec3& scale);
bool SetScale(LPENTITY e, float x, float y, float z);
bool SetScale(LPENTITY e, float uniformScale);
bool MoveEntity(LPENTITY e, float x, float y, float z);       // relative move
bool TurnEntity(LPENTITY e, float pitch, float yaw, float roll); // relative rotation
bool LookAt(LPENTITY e, const Vec3& target, const Vec3& up = Vec3::Up());  // -Z towards target
bool LookAt(LPENTITY e, LPENTITY target, const Vec3& up = Vec3::Up());
bool GetWorldBounds(LPENTITY e, Vec3& outCenter, Vec3& outExtents, float& outSphere);
```

Euler convention (same as the editor inspector): `q = yaw(Y) · pitch(X) · roll(Z)`.
Forward is **−Z**.

---

## Cameras and lights

```cpp
LPENTITY CreateCamera(const char* name = "MainCamera",
                      const Vec3& position = {0, 2, 10}, float fovYDeg = 60.f,
                      bool isMainCamera = true);
LPENTITY GetMainCamera();

LPENTITY CreateDirectionalLight(const char* name = "Sun", const Vec3& position = {5, 8, 5},
                                const Vec3& eulerDeg = {-50, -30, 0},
                                const Vec3& color = {1, 0.98f, 0.95f}, float intensity = 3.f);
LPENTITY CreatePointLight(const char* name = "PointLight", const Vec3& position = {0, 2, 0},
                          const Vec3& color = {1, 1, 1}, float intensity = 4.f, float range = 10.f);
LPENTITY CreateSpotLight(const char* name = "SpotLight", const Vec3& position = {0, 3, 0},
                         const Vec3& eulerDeg = {-60, 0, 0}, const Vec3& color = {1, 1, 1},
                         float intensity = 6.f, float range = 15.f,
                         float innerDeg = 15.f, float outerDeg = 30.f);
```

---

## Models and meshes

```cpp
LPENTITY CreateEntityFromAsset(const char* path, const char* name = nullptr); // e.g. .glb: full hierarchy
bool     PrintAssetTree(const char* path);        // log the node tree of a model file
LPMESH   LoadMesh(const char* path);
bool     SetMesh(LPENTITY e, LPMESH mesh);
bool     SetMeshFromAsset(LPENTITY e, const char* path);
```

### Procedural meshes

```cpp
LPENTITY  CreateMesh(const char* name = "Mesh");   // entity with an empty mesh
LPSURFACE CreateSurface(LPENTITY meshEntity);      // one submesh
int  AddVertex(LPSURFACE s, float x, float y, float z, float u = 0, float v = 0);
int  AddVertex(LPSURFACE s, float x, float y, float z, float u, float v, float nx, float ny, float nz);
bool AddTriangle(LPSURFACE s, int v0, int v1, int v2);
bool VertexNormal(LPSURFACE s, int index, float nx, float ny, float nz);
bool VertexTexCoords(LPSURFACE s, int index, float u, float v);
int  CountVertices(LPSURFACE s);
int  CountTriangles(LPSURFACE s);

// From arrays in one call:
LPMESH   CreateMeshAsset(const MeshData& mesh);
LPENTITY CreateMeshEntity(const MeshData& mesh);
```

`MeshData`: `name`, `vertices` (`MeshVertex { position, normal, uv, color }`),
`vertexCount`, `indices`, `indexCount`, `generateNormals` (fill zero normals, normalize the
rest), `generateTangents`.

---

## Materials and textures

```cpp
// PBR in one struct
struct PBR {
    ColorInput  color = Color(1, 1, 1, 1);   // Color(r,g,b,a) or Texture("path")
    const char* normal = nullptr;  float normalStrength = 1.f;
    const char* orm = nullptr;     // packed occlusion/roughness/metallic
    float roughness = 0.8f, metallic = 0.f, occlusion = 1.f;
    Vec2  uvScale{1, 1}, uvOffset{0, 0};
};
bool SetPBR(LPENTITY e, const PBR& material, bool recursive = true);

// Material files from the editor
LPMATERIAL LoadMaterial(const char* path);                 // .mat
bool       SetMaterialFromAsset(LPENTITY e, const char* path);

// Materials from code
LPMATERIAL CreateLitMaterial(const char* albedoPath = nullptr, Vec4 baseColor = {1,1,1,1},
                             float roughness = 0.8f, float metallic = 0.f);
LPMATERIAL CreateTextureMaterial(const char* albedoPath, int model = MaterialModel::Lit,
                                 Vec4 baseColor = {1,1,1,1}, float roughness = 0.8f, float metallic = 0.f);
LPMATERIAL CreateTextureMaterial(LPTEXTURE texture, int model = MaterialModel::Lit, ...);
LPTEXTURE  LoadTexture(const char* path);

bool SetMaterial(LPENTITY e, LPMATERIAL material);
bool SetMaterialRecursive(LPENTITY root, LPMATERIAL material);
bool SetTexture(LPENTITY e, const char* albedoPath, int model = MaterialModel::Lit, bool recursive = true);
bool SetTexture(LPENTITY e, LPTEXTURE texture, int model = MaterialModel::Lit, bool recursive = true);
```

`MaterialModel::Lit`, `MaterialModel::Unlit`, `MaterialModel::PBR`.

---

## Environment and reflection probes

```cpp
engine::renderer::EnvironmentHandle CreateEnvironmentFromHDR(const char* path,
                                                             float intensity = 1.f,
                                                             bool enableIBL = true);
void SetActiveEnvironment(engine::renderer::EnvironmentHandle environment);

bool BakeReflectionProbe(LPENTITY e, const char* sceneName = "Scene");  // writes Baked/<scene>/<id>.kprobe
void SetReflectionProbesEnabled(bool enabled);
void SetSpecularOcclusion(bool enabled);   bool GetSpecularOcclusion();
void SetProbeDebugView(uint32_t view);     // 0 off, 1 probe per pixel, 2 blend weight, 3 specular occlusion
```

---

## Render settings

`LoadProject` sets these from the project settings (editor tab *Rendering*). A change
stays until the next change, also across scene loads — except exposure and color grading,
which every scene load sets again from the scene.

| Function | Meaning |
|---|---|
| `SetTonemapping(op, exposureEv)` / `GetTonemapping()` | tonemap operator and exposure in EV |
| `SetColorGrading(settings)` / `GetColorGrading()` | white balance, contrast, saturation, lift/gamma/gain, AgX look |
| `SetMsaa(1/2/4)` / `GetMsaa()` | MSAA sample count |
| `SetPostAA(mode)` / `GetPostAA()` | FXAA / SMAA after tonemapping |
| `SetGtaoEnabled` / `GetGtaoEnabled` | ambient occlusion |
| `SetSsrEnabled` / `GetSsrEnabled` | screen-space reflections |
| `SetContactShadowsEnabled` / `GetContactShadowsEnabled` | contact shadows |
| `SetShadowQuality(sunRes, localRes, filter)` / `GetShadowQuality` | tile size 256–4096; filter 0 none, 1 PCF 3×3, 2 PCF 5×5, 3 Poisson, 4 PCSS, 5 PCF 7×7 |
| `SetShading(settings)` / `GetShading()` | BRDF options of the PBR shaders |
| `SetQualityLevel(level)` / `GetQualityLevel()` | Low / Medium / High preset for an options menu; remembered per computer |
| `SetPostProcessWeight(e, w)` / `GetPostProcessWeight(e)` | weight 0..1 of a post-process volume (e.g. damage effect) |

Scripts reach the same values through `ctx.GetRenderSettings()`.

---

## Projects and scenes

```cpp
bool LoadProject(const char* projectFilePath);            // krom-project.json
void ApplyProjectGraphicsSettings(GraphicsConfig& config);

LPSCENE LoadScene(const char* path);         // replaces all non-persistent entities
LPSCENE LoadScene(int sceneIndex);           // index in the project's scene order, 1..Count
int     GetSceneCount();
LPSCENE LoadSceneAdditive(const char* path); // keeps existing entities
LPSCENE LoadSceneAdditive(int sceneIndex);

LPSCENE LoadSceneAsync(const char* path);    // I/O and parsing in the background
bool    IsSceneReady(LPSCENE scene);
bool    ActivateScene(LPSCENE scene);        // main thread: insert into the world

void UnloadScene(LPSCENE scene);
void UnloadAll();
void SetPersistent(LPENTITY e);              // survives LoadScene / UnloadScene
void SetScenePersistent(LPSCENE scene);
LPENTITY FindEntityInScene(LPSCENE scene, const char* name);
```

Loading screen pattern:

```cpp
LPSCENE next = Krom::LoadSceneAsync("Scenes/Level2.kscene");
// ... every frame:
if (Krom::IsSceneReady(next)) {
    Krom::UnloadAll();
    Krom::ActivateScene(next);
}
```

---

## Layers and tags

```cpp
namespace Krom::Layer { Default, EditorGizmo, Transparent, UI, User0..User3, All, None }

bool     SetLayer(LPENTITY e, uint32_t layerMask);           // MeshComponent::layerMask
bool     SetLayerRecursive(LPENTITY root, uint32_t layerMask);
uint32_t GetLayer(LPENTITY e);
bool     SetCameraLayers(LPENTITY camera, uint32_t cullingMask);  // which layers the camera sees
uint32_t GetCameraLayers(LPENTITY camera);

bool        SetTag(LPENTITY e, const char* tag);
const char* GetTag(LPENTITY e);
LPENTITY    FindEntityByTag(const char* tag);
```

---

## Your own components and systems

```cpp
struct Health { float value = 100.f; };

Krom::RegisterComponent<Health>("Health");   // allowed before Graphics()

LPENTITY e = Krom::CreateEntity("Enemy");
Krom::AddComponent(e, Health{50.f});
if (Health* h = Krom::GetComponent<Health>(e)) h->value -= 10.f;
Krom::HasComponent<Health>(e);
Krom::RemoveComponent<Health>(e);

// Runs every frame after the tick callback and before the TransformSystem
Krom::RegisterSystem([](engine::ecs::World& world, float dt) {
    world.View<Health>([](engine::EntityID, Health& h) { /* ... */ });
});
```

Direct access: `GetComponentRegistry()`, `GetWorld()`, `GetJobSystem()` (worker pool for
`ParallelFor`, `Dispatch`, `DispatchReturn` — never call device functions from a job).

---

## Scripts from code

```cpp
Krom::RegisterScriptClass<Jumper>("Jumper");   // or GetScriptRegistry().Register<T>(name)
Krom::AddScript(player, "Jumper");
```

In editor projects this registration is generated for you (`KromRegisterGameScripts`).

---

## Time

```cpp
void  SetTimeScale(float scale);   // 0 = pause, 0.5 = slow motion, clamped to [0, 100]
float GetTimeScale();
void  SetPhysicsInterpolation(bool enabled);   // default on
bool  GetPhysicsInterpolation();
```

---

## Shader warm-up (export)

```cpp
void WarmUpShaders();
int  SpawnShaderWarmupAssets();          // one object per prefab and .mat in front of the camera
void SetParallelShaderCompiles(bool enabled);
bool ShaderCompilesPending();
```

Used by the export's `--warmup-shaders` run; games normally do not call them.
