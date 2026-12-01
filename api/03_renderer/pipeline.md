# Pipeline

`engine::renderer::PipelineDesc` · `engine::renderer::PipelineCache`

A pipeline encodes the complete GPU state for a draw or dispatch call: shaders, vertex layout, rasterizer, blend, depth-stencil, and target formats. Pipelines are created once and reused — `PipelineCache` deduplicates them by hash.

---

## PipelineDesc

```cpp
PipelineDesc desc{};
desc.shaderStages = {
    { vsHandle, ShaderStageMask::Vertex,   "main" },
    { psHandle, ShaderStageMask::Fragment, "main" },
};

desc.vertexLayout.attributes = {
    { VertexSemantic::Position, Format::RGB32_FLOAT, 0, 0  },
    { VertexSemantic::Normal,   Format::RGB32_FLOAT, 0, 12 },
    { VertexSemantic::TexCoord0,Format::RG32_FLOAT,  0, 24 },
};
desc.vertexLayout.bindings = {
    { 0, 32, VertexInputRate::PerVertex },
};

desc.rasterizer.cullMode  = CullMode::Back;
desc.rasterizer.frontFace = WindingOrder::CCW;

desc.depthStencil.depthEnable = true;
desc.depthStencil.depthWrite  = true;
desc.depthStencil.depthFunc   = DepthFunc::Less;

desc.colorFormat = Format::RGBA16_FLOAT;
desc.depthFormat = Format::D24_UNORM_S8_UINT;
desc.topology    = PrimitiveTopology::TriangleList;

PipelineHandle pipeline = device->CreatePipeline(desc);
```

---

## Compute pipeline

```cpp
PipelineDesc compute{};
compute.pipelineClass = PipelineClass::Compute;
compute.shaderStages  = {
    { csHandle, ShaderStageMask::Compute, "main" },
};

PipelineHandle csPipeline = device->CreatePipeline(compute);
```

---

## Rasterizer state

| Field | Default | Notes |
|---|---|---|
| `fillMode` | `Solid` | `Wireframe` for debug |
| `cullMode` | `Back` | `None` disables culling |
| `frontFace` | `CCW` | Winding order of front faces |
| `depthClip` | `true` | Clip against near/far planes |
| `scissorTest` | `false` | Enable the scissor rectangle |
| `depthBias` | `0.f` | Constant depth offset (shadow casters) |
| `depthBiasClamp` | `0.f` | Upper limit of the depth bias |
| `slopeScaledBias` | `0.f` | Slope-dependent depth offset (shadow casters) |

Further `PipelineDesc` fields: `colorFormat` (default `RGBA8_UNORM_SRGB`), `depthFormat`
(default `D24_UNORM_S8_UINT`), `sampleCount` (MSAA), up to `kMaxExtraColorTargets`
additional color targets (`extraColorFormats`, `extraColorCount`, `extraColorWriteMask`)
for multiple render targets such as the opaque pass's SSR output, and `debugName`.

---

## Blend state

Transparent materials require blend enabled:

```cpp
BlendState blend{};
blend.blendEnable   = true;
blend.srcBlend      = BlendFactor::SrcAlpha;
blend.dstBlend      = BlendFactor::InvSrcAlpha;
blend.blendOp       = BlendOp::Add;
blend.srcBlendAlpha = BlendFactor::One;
blend.dstBlendAlpha = BlendFactor::Zero;
blend.blendOpAlpha  = BlendOp::Add;

desc.blendStates[0] = blend;
```

---

## PipelineCache

`engine::renderer::PipelineCache` — `renderer/PipelineCache.hpp`

Stores and retrieves pipelines by `PipelineKey`. Materials use this cache internally — direct access is only needed when building pipelines outside the material system.

```cpp
PipelineCache cache;

PipelineHandle p = cache.GetOrCreate(key, [&](const PipelineKey&) {
    return device->CreatePipeline(desc);   // only called on a cache miss
});
cache.Contains(key);
cache.Insert(key, handle);
cache.Clear();

cache.Size(); cache.HitCount(); cache.MissCount(); cache.ResetStats();
```

Pipelines are keyed by a `PipelineKey` built from the pipeline-relevant state
(`MaterialRuntimeBridge::BuildPipelineKey`). Two descriptions that produce identical
state return the same handle.

---

## Destroying a pipeline

```cpp
device->DestroyPipeline(pipeline);
```

Do not destroy pipelines that may still be in flight on the GPU. Wait for the frame fence before destroying.
