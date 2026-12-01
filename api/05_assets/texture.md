# Texture

`engine::assets::TextureAsset` · `engine::TextureHandle`

Texture assets hold CPU-side pixel data and metadata. The GPU representation is a
`TextureHandle` that maps to a backend resource.

---

## Loading a texture

```cpp
TextureHandle handle = pipeline.LoadTexture("textures/rock_albedo.png");
TextureHandle normal = pipeline.LoadTexture("textures/rock_normal.png",
                                            assets::TextureLoadRole::NormalMap);
TextureHandle rough  = pipeline.LoadTexture("textures/rock_rough.png",
                                            assets::TextureLoadRole::LinearData);
pipeline.UploadPendingGpuAssets();

TextureHandle gpuHandle = pipeline.GetGpuTexture(handle);
```

The load role decides the color space: `Auto` guesses from the file, `LinearData` keeps
values linear (roughness, metallic, masks), `NormalMap` marks the texture as a normal map
(linear, optionally BC5-encoded).

Pass `gpuHandle` to material bindings and shader resource slots. Use the CPU `handle` to
query the registry for pixel data or asset state.

---

## Accessing CPU data

```cpp
const assets::TextureAsset* asset = registry.textures.Get(handle);
if (!asset) return;

asset->width       // pixels
asset->height
asset->depth       // 1 for 2D textures
asset->mipLevels
asset->arraySize
asset->format      // TextureFormat enum
asset->isCubemap
asset->pixelData   // raw bytes
asset->loadRole    // role used at load time

asset->metadata.semantic        // Color, Normal, Data, HDR, Depth
asset->metadata.colorSpace      // ColorSpace::SRGB or Linear
asset->metadata.normalEncoding  // None, RGB, BC5_XY
asset->metadata.generateMipmaps
```

---

## Texture formats

| Format | Use |
|---|---|
| `RGBA8_UNORM` | General-purpose color |
| `RGBA8_SRGB` | Albedo / diffuse (gamma-correct) |
| `R8_UNORM` | Single-channel mask or roughness |
| `RG8_UNORM` | Two-channel (e.g. packed normals) |
| `BC1` | DXT1 — opaque color compression |
| `BC3` | DXT5 — color + alpha |
| `BC4` | Single-channel compressed (roughness, AO) |
| `BC5` | Two-channel compressed (normal maps XY) |
| `BC7` | High-quality color + alpha |
| `RGBA16F` | HDR images, environment maps |
| `R11G11B10F` | HDR color without alpha |
| `DEPTH24_STENCIL8` | Depth-stencil buffer |
| `DEPTH32F` | High-precision depth |

---

## Binding a texture to a material

```cpp
materials.SetTexture(matHandle, "albedo", gpuHandle);
materials.MarkDirty(matHandle);
```

The parameter name is the one declared by the material (see [Material](../03_renderer/material)).
Materials made in the editor reference textures by path in their `.mat` file instead.

---

## Asset state

```cpp
asset->state               // AssetState::Loaded, ::Failed, ...
asset->path                // file path
asset->gpuStatus.uploaded  // true after GPU upload
asset->gpuStatus.dirty     // true when hot-reload is pending
```

---

## Cubemaps and HDR environments

```cpp
const assets::TextureAsset* asset = registry.textures.Get(handle);
bool isCubemap = asset->isCubemap;  // arraySize == 6 for a standard cubemap
```

Equirectangular `.hdr` images are loaded as 2D HDR textures and converted to cubemaps when
they are used as an environment (see [IBL / Environment](../03_renderer/ibl)).
