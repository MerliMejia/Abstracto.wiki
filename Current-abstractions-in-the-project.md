# Current abstractions in the project

The useful way to read the project now is from the lowest reusable layer upward.

## 1. Bootstrap and frame lifecycle layer

This is the smallest high-level entry into the renderer. It gives you a window, a Vulkan backend, and a frame lifecycle without forcing you into an engine architecture.

- `WindowSize`
- `AppWindow`
- `BackendConfig`
- `FrameState`
- `VulkanBackend`

This layer is for "get Vulkan on screen and own the frame loop yourself."

## 2. Backend context layer

This layer breaks Vulkan setup and per-frame orchestration into focused, inspectable context objects.

- `InstanceContext`
- `SurfaceContext`
- `DeviceContext`
- `SwapchainContext`
- `CommandContext`
- `FrameSync`

These abstractions are the lowest reusable Vulkan layer in the repo. `VulkanBackend` is mostly a coordinator over these contexts.

## 3. Geometry and draw-resource layer

This layer owns vertex formats, mesh containers, GPU geometry buffers, fullscreen geometry, and the OBJ-backed helpers that still live inside the renderer repo.

- `Vertex`
- `GeometryVertex`
- `FullscreenVertex`
- `Mesh`
- `TypedMesh<T>`
- `VertexMesh`
- `ObjMesh`
- `ImportedGeometryMesh`
- `ObjGeometryMesh`
- `FullscreenMesh`
- `buildFullscreenQuadMesh`
- `ModelMaterialData`
- `ObjMaterialData`
- `ModelSubmesh`
- `ObjSubmesh`

Supporting mesh-import helpers also live here:

- `ObjData`
- `ObjVertexRef`
- `BuiltObjMeshData<TVertex>`
- `resolveObjAssetPath`
- `buildSubmeshName`
- `loadObjData`
- `buildMeshFromObj`

This layer is where raw geometry becomes something the renderer can draw.

## 4. Material, texture, and descriptor resource layer

This layer manages renderer-owned GPU resources and descriptor-side data binding.

- `TextureEncoding`
- `Texture`
- `FloatTexture2D`
- `CubemapTexture`
- `Sampler`
- `FrameDescriptorBindings`
- `DescriptorBindings`
- `MaterialUniformData`
- `FrameGeometryUniforms`
- `GeometryUniformData`
- `SkinPaletteBindings`
- `SkinPaletteUniformData`
- `ModelMaterialSet`
- `RenderUtils`

This is the "resource translation" layer of the renderer: textures, samplers, material data, frame-global geometry uniforms, and descriptor-backed bindings that passes can consume.

## 5. Image-based lighting layer

This layer packages the renderer's IBL workflow, from bake settings to the baked runtime resources.

- `ProceduralSkySettings`
- `ImageBasedLightingBakeSettings`
- `CubemapMipLevelData`
- `BakedImageBasedLightingData`
- `ImageBasedLighting`
- `ImageBasedLightingBaker`

This layer is renderer-specific lighting infrastructure, not a scene system.

## 6. Rendering core layer

This is the architectural center of `Abstracto`. It defines the contracts for render passes, pass composition, pass-owned resources, sampled outputs, and raster pipeline configuration.

- `RenderItem`
- `RenderPassContext`
- `RenderPass`
- `PassRenderer`
- `ShaderProgram`
- `PipelineSpec`
- `SampledImageResource`
- `PassUniformSet<T>`
- `PassImageSet`
- `PassImageBinding`
- `DescriptorBindingSpec`
- `sampledImageBindingSpec`
- `RasterAttachmentFormat`
- `RasterColorAttachmentConfig`
- `RasterPassAttachmentConfig`
- `RasterDepthBiasState`
- `VertexInputLayoutSpec`
- `RasterRenderPass`
- `SceneRenderPass`
- `UniformSceneRenderPass<TUniform, TPush>`
- `FullscreenImageInputBinding`
- `FullscreenRenderPass`
- `MeshRenderPass`
- `UniformMeshRenderPass<TUniform, TPush>`

This is the layer to study if you want to understand how `Abstracto` turns Vulkan into reusable pass-oriented building blocks without hiding the underlying rendering model.

## 7. Debug geometry helper layer

This layer is small, but useful. It provides renderer-owned helper geometry for debug visualization.

- `DebugLightMeshes`

This belongs to the renderer because it is just reusable debug drawing geometry, not editor logic.

## 8. Concrete pass layer

This layer turns the generic rendering core into actual renderer features.

- `GeometryPass`
- `ShadowPass`
- `LightPass`
- `PbrPass`
- `TonemapPass`
- `DebugPresentPass`
- `DebugPass`
- `DebugOverlayPass`
- `ImGuiPass`

Pass-specific payloads and enums also belong here:

- `GeometryPassPushConstant`
- `ShadowPassPushConstant`
- `ShadowPassUniformData`
- `LightPassPushConstant`
- `PbrDebugView`
- `PbrLightType`
- `PbrLightInput`
- `PbrLightUniformData`
- `PbrPassUniformData`
- `TonemapOperator`
- `TonemapPassPushConstant`
- `DebugPresentPassPushConstant`
- `DebugOverlayFrameUniformData`
- `DebugOverlayPushConstant`
- `DebugOverlayInstance`
- `DebugOverlayMarkerType`
- `DebugOverlayMarker`

This is the layer to study when you want to see how the reusable pass abstractions are applied to real renderer features such as G-buffer generation, shadow maps, fullscreen lighting, tonemapping, debug presentation, overlays, and UI composition.

## How to use the layers

- If you only want a Vulkan window, device, swapchain, and frame sync, start with `AppWindow`, `BackendConfig`, and `VulkanBackend`.
- If you want maximum control over the Vulkan setup, work directly with `InstanceContext`, `SurfaceContext`, `DeviceContext`, `SwapchainContext`, `CommandContext`, and `FrameSync`.
- If you want renderer-owned geometry and buffers, build on `Mesh`, `TypedMesh<T>`, `ImportedGeometryMesh`, `ObjMesh`, `ObjGeometryMesh`, and `FullscreenMesh`.
- If you want renderer-owned textures, descriptor bindings, and per-frame GPU data, work with `Texture`, `Sampler`, `DescriptorBindings`, `FrameGeometryUniforms`, `SkinPaletteBindings`, and `ModelMaterialSet`.
- If you want image-based lighting support, use `ImageBasedLighting`, `ImageBasedLightingBaker`, and the related bake/configuration data types directly.
- If you want reusable rendering infrastructure, extend `RenderPass`, `RasterRenderPass`, `SceneRenderPass`, `UniformSceneRenderPass<TUniform, TPush>`, `FullscreenRenderPass`, or `UniformMeshRenderPass<TUniform, TPush>`.
- If you want to chain passes together into a renderer, use `PassRenderer` plus pass-owned uniform/image resources.
- If you want renderer-ready features without building your own pass from scratch, use `GeometryPass`, `ShadowPass`, `PbrPass`, `TonemapPass`, `DebugPresentPass`, `DebugOverlayPass`, and `ImGuiPass`.

## Suggested reading order

If your goal is to study the abstractions in the order they build on each other, read them like this:

1. `AppWindow`, `BackendConfig`, `VulkanBackend`
2. the backend contexts
3. `Mesh`, `Texture`, `DescriptorBindings`, `FrameGeometryUniforms`
4. `RenderPass`, `RasterRenderPass`, `SceneRenderPass`, `FullscreenRenderPass`
5. `PassRenderer`
6. the concrete passes such as `GeometryPass`, `ShadowPass`, `PbrPass`, and `TonemapPass`
