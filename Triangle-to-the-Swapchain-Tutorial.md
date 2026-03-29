# Triangle to the Swapchain Tutorial

This tutorial builds the smallest useful renderer example on top of `Abstracto` API: one window, one Vulkan backend, one custom `SceneRenderPass`, one triangle mesh, one `PassRenderer`, and presentation directly to the swapchain.

## Goal

By the end, you will have:

- a custom `TrianglePass`
- a triangle mesh using the renderer's default `Vertex` format
- a `PassRenderer` with a single pass
- output written directly to the swapchain

## Files You Will Touch

- `resources/shaders/triangle_pass.slang`
- `apps/module_examples/renderer/main.cpp`

## Step 1: Create the shader

Create `resources/shaders/triangle_pass.slang`:

```slang
struct VSInput {
  [[vk::location(0)]] float3 pos;
  [[vk::location(1)]] float3 color;
  [[vk::location(2)]] float2 texCoord;
};

struct VSOutput {
  float4 position : SV_Position;
  [[vk::location(0)]] float3 color;
};

[shader("vertex")]
VSOutput vertMain(VSInput input) {
  VSOutput output;
  output.position = float4(input.pos, 1.0);
  output.color = input.color;
  return output;
}

[shader("fragment")]
float4 fragMain(VSOutput input) : SV_Target {
  return float4(input.color, 1.0);
}
```

### Why include `texCoord` if the shader does not use it?

Because the default renderer `Vertex` format still contains:

- `pos`
- `color`
- `texCoord`

For this tutorial, it is simpler to reuse the built-in vertex layout instead of introducing a custom vertex type.

## Step 2: Replace the renderer example entry point

Replace `apps/module_examples/renderer/main.cpp` with this:

```cpp
#include "renderer/backend/AppWindow.h"
#include "renderer/backend/BackendConfig.h"
#include "renderer/backend/CommandContext.h"
#include "renderer/backend/DeviceContext.h"
#include "renderer/backend/SwapchainContext.h"
#include "renderer/backend/VulkanBackend.h"
#include "renderer/core/PassRenderer.h"
#include "renderer/core/PipelineSpec.h"
#include "renderer/core/SceneRenderPass.h"
#include "renderer/resources/Mesh.h"
#include <cstdlib>
#include <exception>
#include <iostream>
#include <memory>
#include <vector>

namespace {

constexpr int WINDOW_WIDTH = 1280;
constexpr int WINDOW_HEIGHT = 720;
constexpr uint32_t MAX_FRAMES_IN_FLIGHT = 2;

class TrianglePass : public SceneRenderPass {
public:
  explicit TrianglePass(PipelineSpec spec)
      : SceneRenderPass(
            std::move(spec),
            RasterPassAttachmentConfig{
                .useColorAttachment = true,
                .useDepthAttachment = false,
                .useMsaaColorAttachment = false,
                .resolveToSwapchain = false,
                .useSwapchainColorAttachment = true,
                .clearColor = {0.08f, 0.08f, 0.10f, 1.0f},
            }) {}
};

class TriangleApp {
public:
  void run() {
    initWindow();
    initVulkan();
    mainLoop();
    cleanup();
  }

private:
  AppWindow window;
  VulkanBackend backend;
  BackendConfig config{
      .appName = "Triangle To Swapchain",
      .maxFramesInFlight = MAX_FRAMES_IN_FLIGHT,
  };

  PassRenderer renderer;
  VertexMesh triangleMesh;
  std::vector<RenderItem> renderItems;
  TrianglePass *trianglePass = nullptr;

  DeviceContext &deviceContext() { return backend.device(); }
  SwapchainContext &swapchainContext() { return backend.swapchain(); }
  CommandContext &commandContext() { return backend.commands(); }

  void initWindow() {
    window.create(WINDOW_WIDTH, WINDOW_HEIGHT, "Triangle To Swapchain");
  }

  void initVulkan() {
    backend.initialize(window, config);

    triangleMesh.setGeometry(
        {
            Vertex{{0.0f, -0.6f, 0.0f}, {1.0f, 0.2f, 0.2f}, {0.5f, 1.0f}},
            Vertex{{0.6f, 0.6f, 0.0f}, {0.2f, 1.0f, 0.2f}, {1.0f, 0.0f}},
            Vertex{{-0.6f, 0.6f, 0.0f}, {0.2f, 0.4f, 1.0f}, {0.0f, 0.0f}},
        },
        {0, 1, 2});

    triangleMesh.createVertexBuffer(commandContext(), deviceContext());
    triangleMesh.createIndexBuffer(commandContext(), deviceContext());

    auto trianglePassLocal = std::make_unique<TrianglePass>(PipelineSpec{
        .shaderPath = "resources/shaders/triangle_pass.spv",
        .cullMode = vk::CullModeFlagBits::eNone,
        .enableDepthTest = false,
        .enableDepthWrite = false,
    });

    trianglePass = trianglePassLocal.get();
    renderer.addPass(std::move(trianglePassLocal));
    renderer.initialize(deviceContext(), swapchainContext());

    renderItems = {
        RenderItem{
            .mesh = &triangleMesh,
            .targetPass = trianglePass,
        },
    };
  }

  void drawFrame() {
    auto frameState = backend.beginFrame(window);
    if (!frameState.has_value()) {
      backend.recreateSwapchain(window);
      renderer.recreate(deviceContext(), swapchainContext());
      return;
    }

    renderer.record(commandContext().commandBuffer(frameState->frameIndex),
                    swapchainContext(), renderItems, frameState->frameIndex,
                    frameState->imageIndex);

    if (backend.endFrame(*frameState, window)) {
      backend.recreateSwapchain(window);
      renderer.recreate(deviceContext(), swapchainContext());
    }
  }

  void mainLoop() {
    while (!window.shouldClose()) {
      window.pollEvents();
      drawFrame();
    }

    backend.waitIdle();
  }

  void cleanup() { window.destroy(); }
};

} // namespace

int main() {
  try {
    TriangleApp app;
    app.run();
  } catch (const std::exception &e) {
    std::cerr << e.what() << std::endl;
    return EXIT_FAILURE;
  }

  return EXIT_SUCCESS;
}
```

## Step 3: Understand the pass

The custom pass is deliberately small:

```cpp
class TrianglePass : public SceneRenderPass {
public:
  explicit TrianglePass(PipelineSpec spec)
      : SceneRenderPass(
            std::move(spec),
            RasterPassAttachmentConfig{
                .useColorAttachment = true,
                .useDepthAttachment = false,
                .useMsaaColorAttachment = false,
                .resolveToSwapchain = false,
                .useSwapchainColorAttachment = true,
            }) {}
};
```

That configuration means:

- render color
- no depth buffer
- no MSAA color target
- no offscreen resolve step
- write directly to the swapchain image

## Step 4: Understand the mesh

This is the triangle:

```cpp
triangleMesh.setGeometry(
    {
        Vertex{{0.0f, -0.6f, 0.0f}, {1.0f, 0.2f, 0.2f}, {0.5f, 1.0f}},
        Vertex{{0.6f, 0.6f, 0.0f}, {0.2f, 1.0f, 0.2f}, {1.0f, 0.0f}},
        Vertex{{-0.6f, 0.6f, 0.0f}, {0.2f, 0.4f, 1.0f}, {0.0f, 0.0f}},
    },
    {0, 1, 2});
```

Then the vertex and index data are uploaded to GPU buffers:

```cpp
triangleMesh.createVertexBuffer(commandContext(), deviceContext());
triangleMesh.createIndexBuffer(commandContext(), deviceContext());
```

At this point the geometry is renderer-ready.

## Step 5: Understand the routing

This is the important renderer concept:

```cpp
renderItems = {
    RenderItem{
        .mesh = &triangleMesh,
        .targetPass = trianglePass,
    },
};
```

A `RenderItem` is how geometry gets routed into a pass.

In this tutorial:

- `mesh` says what to draw
- `targetPass` says which pass should draw it

Because there is only one pass, this is simple. In larger examples, the same renderer can route different draw items to different passes.

## Step 6: Understand the frame loop

Each frame does three things:

1. acquire a swapchain image with `backend.beginFrame(window)`
2. record the pass chain through `renderer.record(...)`
3. submit and present with `backend.endFrame(...)`

If the swapchain becomes out of date, recreate the swapchain and recreate the renderer passes:

```cpp
backend.recreateSwapchain(window);
renderer.recreate(deviceContext(), swapchainContext());
```

## Step 7: Build and run

```bash
cmake -S . -B build
cmake --build build -j4
./build/Abstracto
```

The main `Abstracto` target currently builds from `apps/module_examples/renderer/main.cpp`, so replacing that file is enough for this tutorial.

If `slangc` is installed, CMake can regenerate `resources/shaders/triangle_pass.spv` automatically from the `.slang` file.

If `slangc` is not installed, compile the shader manually:

```bash
slangc resources/shaders/triangle_pass.slang \
  -target spirv \
  -profile glsl_450 \
  -emit-spirv-directly \
  -o resources/shaders/triangle_pass.spv
```

Then build again.

## What you built

You now have:

- one custom `SceneRenderPass`
- one triangle mesh
- one `RenderItem`
- one `PassRenderer`
- direct rendering to the swapchain

## Mental model recap

- `VulkanBackend` owns the low-level frame lifecycle
- `PassRenderer` owns and runs the pass chain
- a pass decides how and where it renders
- meshes become `RenderItem`s
- `RenderItem.targetPass` routes geometry into a specific pass

This is one of the simplest examples of what `Abstracto` is for: keeping Vulkan explicit, but organizing the renderer into reusable layers you can study one at a time.

Next: [Animated Triangle with a Pass‐Owned Uniform or Push Constant](https://github.com/MerliMejia/Abstracto/wiki/Animated-Triangle-with-a-Pass%E2%80%90Owned-Uniform-or-Push-Constant)
