## Minimal code

The following snippet is the smallest bootstrap needed to open a window and initialize the renderer backend. The `TODO` blocks mark the places where the rest of the rendering pipeline should be added later.

```cpp
#include "backend/AppWindow.h"
#include "backend/BackendConfig.h"
#include "backend/VulkanBackend.h"

#include <cstdlib>
#include <exception>
#include <iostream>

constexpr uint32_t WIDTH = 1280;
constexpr uint32_t HEIGHT = 720;
constexpr uint32_t MAX_FRAMES_IN_FLIGHT = 2;

class MinimalRendererApp {
public:
  void run() {
    initWindow();
    initRenderer();
    mainLoop();
    shutdown();
  }

private:
  AppWindow window;
  VulkanBackend backend;
  BackendConfig config{
      .appName = "Abstracto",
      .maxFramesInFlight = MAX_FRAMES_IN_FLIGHT};

  void initWindow() {
    window.create(WIDTH, HEIGHT, "Abstracto");
  }

  void initRenderer() {
    backend.initialize(window, config);

    // TODO: Load meshes, textures, and any scene data.
    // TODO: Create render passes and graphics pipelines.
    // TODO: Allocate frame resources, descriptor sets, and uniform buffers.
  }

  void drawFrame() {
    // TODO: Start the frame once the render path is implemented.
    // auto frameState = backend.beginFrame(window);
    // if (!frameState.has_value()) {
    //   backend.recreateSwapchain(window);
    //   return;
    // }

    // TODO: Record commands into:
    // backend.commands().commandBuffer(frameState->frameIndex)

    // TODO: Submit and present once command recording is ready.
    // bool shouldRecreate = backend.endFrame(*frameState, window);
    // if (shouldRecreate) {
    //   backend.recreateSwapchain(window);
    // }
  }

  void mainLoop() {
    while (!window.shouldClose()) {
      window.pollEvents();

      // For now, this keeps the window open.
      // Replace this with drawFrame() when the renderer is ready.
      // drawFrame();
    }

    backend.waitIdle();
  }

  void shutdown() {
    window.destroy();
  }
};

int main() {
  try {
    MinimalRendererApp app;
    app.run();
  } catch (const std::exception& error) {
    std::cerr << error.what() << std::endl;
    return EXIT_FAILURE;
  }

  return EXIT_SUCCESS;
}
```

## Abstraction layers

Abstracto is designed as a collection of abstractions, not as a rigid framework. That means you can use whichever layer is most convenient for your needs. You can stay very low-level and control things manually, or you can build on the higher-level systems and let them organize more of the renderer for you.

In practice, that means you are free to:
- use only the window and backend bootstrap,
- work directly with the Vulkan-related contexts,
- build your own custom render pass types,
- or use the higher-level pass system that the project already provides.

### Current abstractions in the project

#### 1. Application and bootstrap layer
This is the entry point layer that gets the app running.

- `AppWindow`
- `BackendConfig`
- `VulkanBackend`
- `FrameState`

This layer is useful when you just want a minimal renderer skeleton with a window, swapchain lifecycle, and frame begin/end flow.

#### 2. Backend context layer
This layer splits Vulkan setup into smaller responsibilities.

- `InstanceContext`
- `SurfaceContext`
- `DeviceContext`
- `SwapchainContext`
- `CommandContext`
- `FrameSync`

These abstractions are the low-level engine room of the project. If you want more control, you can use these pieces directly instead of relying only on `VulkanBackend`.

#### 3. Renderable resource layer
This layer handles the assets and GPU-facing data used by rendering.

- `Mesh`
- `TypedMesh<T>`
- `ObjMesh`
- `ObjGeometryMesh`
- `Texture`
- `Sampler`
- `FrameUniforms`
- `DescriptorBindings`
- `RenderUtils`

This is where geometry, textures, samplers, uniform buffers, and helper GPU operations are organized.

#### 4. Rendering core layer
This is the base rendering architecture.

- `RenderPass`
- `RenderItem`
- `RenderPassContext`
- `PassRenderer`
- `PipelineSpec`
- `ShaderProgram`
- `SampledImageResource`

This layer defines the contracts and shared building blocks for rendering. It is the bridge between raw Vulkan resources and reusable rendering behavior.

#### 5. Pass composition layer
This layer is where rendering abstractions become more expressive.

- `RasterRenderPass`
- `SceneRenderPass`
- `FullscreenRenderPass`
- `UniformSceneRenderPass<TUniform, TPush>`
- `UniformMeshRenderPass<TUniform, TPush>`

Supporting pass-related abstractions also live here:

- `PassUniformSet<T>`
- `PassImageSet`
- `PassImageBinding`
- `FullscreenImageInputBinding`
- `DescriptorBindingSpec`
- `RasterPassAttachmentConfig`
- `RasterColorAttachmentConfig`
- `VertexInputLayoutSpec`

This layer makes it easier to define rendering behavior in terms of passes, resources, attachments, and draw intent instead of repeating the same Vulkan setup every time.

#### 6. Project-specific pass layer
This is where the abstractions are turned into actual renderer features.

- `GeometryPass`
- `LightPass`
- `DebugPass`

These are concrete passes built on top of the reusable rendering layers below them.

## Why this matters

Because the project is built as a stack of abstractions, you are not forced into one single way of working. You can use the exact layer that makes sense for your problem.

For example:
- If you want maximum control, you can work closer to the backend contexts.
- If you want reusable rendering infrastructure, you can extend `RenderPass`, `RasterRenderPass`, `SceneRenderPass`, or `FullscreenRenderPass`.
- If the existing passes already match your needs, you can use them directly.

## Where Abstracto really shines

The highest abstraction layer is where the project really shines: the render pass system.

That is the point where Vulkan stops feeling like a pile of disconnected moving parts and starts feeling like a renderer with structure. Instead of thinking only about devices, command buffers, and synchronization, you can think in terms of rendering stages, inputs, outputs, and responsibilities.

That is also the next step: in the following section, we will see this layer in action by showing how to create render passes.
