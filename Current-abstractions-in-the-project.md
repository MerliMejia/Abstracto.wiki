#### 1. Application and bootstrap layer
This layer is the executable entry point and the thin bootstrap around the Vulkan backend.

- `MinimalRendererApp`
- `AppWindow`
- `WindowSize`
- `BackendConfig`
- `VulkanBackend`
- `FrameState`

This is still a scaffold-oriented layer: `main.cpp` initializes the window and backend, but the actual frame recording path is intentionally left as TODO-driven application code.

#### 2. Backend context layer
This layer breaks Vulkan initialization and frame orchestration into focused context objects.

- `InstanceContext`
- `SurfaceContext`
- `DeviceContext`
- `SwapchainContext`
- `CommandContext`
- `FrameSync`

These abstractions are the low-level engine room of the project. `VulkanBackend` is mostly a coordinator that composes them into a usable frame lifecycle.

#### 3. Geometry and model asset layer
This layer owns mesh data, imported model metadata, GPU geometry buffers, and scene-facing model loading.

- `Mesh`
- `TypedMesh<T>`
- `Vertex`
- `GeometryVertex`
- `FullscreenVertex`
- `VertexMesh`
- `ObjMesh`
- `ImportedGeometryMesh`
- `ObjGeometryMesh`
- `FullscreenMesh`
- `buildFullscreenQuadMesh`
- `ModelAsset`
- `ObjModelAsset`
- `GltfModelAsset`
- `RenderableModel`
- `ModelSubmesh`
- `ObjSubmesh`
- `ModelMaterialData`
- `ObjMaterialData`

Supporting OBJ import helpers also live here:

- `ObjData`
- `ObjVertexRef`
- `BuiltObjMeshData<TVertex>`
- `resolveObjAssetPath`
- `buildObjMaterials`
- `buildSubmeshName`
- `loadObjData`
- `buildMeshFromObj`

This is where raw geometry becomes renderable scene data, including submesh/material partitioning and model-format-specific loading.

#### 4. Material, texture, and image-based lighting resource layer
This layer manages GPU-facing textures, samplers, per-material bindings, per-frame geometry uniforms, and IBL assets.

- `Texture`
- `FloatTexture2D`
- `CubemapTexture`
- `Sampler`
- `DescriptorBindings`
- `FrameGeometryUniforms`
- `ModelMaterialSet`
- `ImageBasedLighting`
- `ImageBasedLightingBaker`
- `RenderUtils`

Supporting resource and data types also live here:

- `TextureEncoding`
- `Sampler::Config`
- `MaterialUniformData`
- `GeometryUniformData`
- `ProceduralSkySettings`
- `ImageBasedLightingBakeSettings`
- `CubemapMipLevelData`
- `BakedImageBasedLightingData`

This is the project’s asset-to-GPU translation layer. It covers ordinary textures, generated fallback textures, material descriptor sets, BRDF LUTs, cubemaps, and cached image-based-lighting bake outputs.

#### 5. Rendering core layer
This layer defines the rendering contracts, pass composition model, pipeline description, and reusable pass-side resource containers.

- `RenderPass`
- `RenderItem`
- `RenderPassContext`
- `PassRenderer`
- `PipelineSpec`
- `ShaderProgram`
- `SampledImageResource`
- `RasterRenderPass`
- `SceneRenderPass`
- `FullscreenRenderPass`
- `UniformSceneRenderPass<TUniform, TPush>`
- `MeshRenderPass`
- `UniformMeshRenderPass<TUniform, TPush>`
- `PassUniformSet<T>`
- `PassImageSet`

Supporting rendering configuration types also live here:

- `PassImageBinding`
- `FullscreenImageInputBinding`
- `DescriptorBindingSpec`
- `sampledImageBindingSpec`
- `RasterAttachmentFormat`
- `RasterColorAttachmentConfig`
- `RasterPassAttachmentConfig`
- `MeshPassAttachmentConfig`
- `VertexInputLayoutSpec`

This is the architectural center of the renderer. It bridges raw Vulkan resources and reusable rendering behavior, especially through dynamic rendering, descriptor layout generation, attachment ownership, and pass-local resource binding.

#### 6. Concrete pass layer
This layer turns the generic rendering framework into actual renderer features.

- `GeometryPass`
- `LightPass`
- `PbrPass`
- `TonemapPass`
- `DebugPass`
- `ImGuiPass`

Pass-specific enums and push-constant payloads also belong here:

- `LightPassPushConstant`
- `DebugPassPushConstant`
- `PbrDebugView`
- `PbrPassPushConstant`
- `TonemapPassPushConstant`
- `TonemapOperator`

This is where the project’s deferred/PBR pipeline is assembled: G-buffer generation, fullscreen lighting, tonemapping, debug visualization, and UI composition.

#### 7. Debug and editor-facing tooling layer
This layer provides the runtime inspection and interaction tools used to drive the renderer.

- `PresentedOutput`
- `DefaultDebugUISettings`
- `DefaultDebugUICallbacks`
- `DefaultDebugCameraController`
- `DefaultDebugUIResult`
- `DefaultDebugUIBindings`
- `DefaultDebugUI`

This layer is project-specific tooling rather than renderer infrastructure. It exposes material editing, camera control, output switching, tonemap controls, light tuning, and image-based-lighting bake controls on top of the rendering stack.

#### How to use them?
- If you only want the minimal app skeleton, you can use `AppWindow`, `BackendConfig`, and `VulkanBackend` to get a window, swapchain lifecycle, and frame flow up and running.
- If you want maximum control over Vulkan setup and frame orchestration, you can work directly with `InstanceContext`, `SurfaceContext`, `DeviceContext`, `SwapchainContext`, `CommandContext`, and `FrameSync`.
- If you want to manage geometry yourself, you can build directly on `Mesh`, `TypedMesh<T>`, `ImportedGeometryMesh`, `ObjMesh`, `ObjGeometryMesh`, or `FullscreenMesh`.
- If you want model-loading support without committing to the full renderer stack, you can use `ModelAsset`, `ObjModelAsset`, `GltfModelAsset`, and `RenderableModel`.
- If you want to manage materials and GPU resource binding yourself, you can work with `DescriptorBindings`, `FrameGeometryUniforms`, `ModelMaterialSet`, `Texture`, `FloatTexture2D`, `CubemapTexture`, and `Sampler`.
- If you want image-based lighting support, you can use `ImageBasedLighting`, `ImageBasedLightingBaker`, and the related bake/configuration data types directly.
- If you want reusable rendering infrastructure, you can extend `RenderPass`, `RasterRenderPass`, `SceneRenderPass`, `FullscreenRenderPass`, or `UniformSceneRenderPass<TUniform, TPush>`.
- If you want reusable per-pass data management, you can compose passes with `PassUniformSet<T>`, `PassImageSet`, `SampledImageResource`, `PipelineSpec`, and the attachment and descriptor binding specs.
- If you want to assemble a renderer from multiple passes, you can use `PassRenderer` to initialize, recreate, and record them in sequence.
- If you want project-specific rendering features without writing new pass types from scratch, you can use `GeometryPass`, `LightPass`, `PbrPass`, `TonemapPass`, `DebugPass`, and `ImGuiPass` directly.
- If you want runtime inspection and tuning tools on top of the renderer, you can use `DefaultDebugUI`, `DefaultDebugCameraController`, and the related debug UI settings and callbacks.