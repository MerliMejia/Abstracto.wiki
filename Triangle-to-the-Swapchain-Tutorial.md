This tutorial builds the smallest useful example on top of this renderer's highest-level API: one `SceneRenderPass`, one mesh, one `RenderItem`, and presentation directly to the swapchain.

You will write a custom shader for this tutorial.

## Goal

By the end, you will have:

- a custom `TrianglePass`
- a triangle mesh using the project's `Vertex` format
- a `PassRenderer` with a single pass
- output written straight to the swapchain

## Files You Will Touch

- `assets/shaders/triangle_pass.slang`
- `CMakeLists.txt`
- `src/main.cpp`

## Step 1: Create the Shader

Create `assets/shaders/triangle_pass.slang`:

```slang
struct VSInput {
    [[vk::location(0)]] float3 position;
    [[vk::location(1)]] float3 color;
    [[vk::location(2)]] float2 uv;
};

struct VSOutput {
    float4 position : SV_Position;
    [[vk::location(0)]] float3 color;
};

[shader("vertex")]
VSOutput vertMain(VSInput input) {
    VSOutput output;
    output.position = float4(input.position, 1.0);
    output.color = input.color;
    return output;
}

[shader("fragment")]
float4 fragMain(VSOutput input) : SV_Target {
    return float4(input.color, 1.0);
}
```

### Why include `uv` if it is unused?

Because the project's default `Vertex` format already contains:

- `position`
- `color`
- `texCoord`

For this tutorial, we reuse that layout instead of creating a custom vertex type.

## Step 2: Add the Shader to CMake

Open `CMakeLists.txt` and find `ABSTRACTO_SLANG_SOURCES`.

Add this line near the other shader entries:

```cmake
${ABSTRACTO_SHADER_DIR}/triangle_pass.slang
```

Example:

```cmake
set(ABSTRACTO_SLANG_SOURCES
  ${ABSTRACTO_SHADER_DIR}/triangle_pass.slang
  ${ABSTRACTO_SHADER_DIR}/test_pass.slang
  ${ABSTRACTO_SHADER_DIR}/debug_gbuffer_pass.slang
  ${ABSTRACTO_SHADER_DIR}/geometry_pass.slang
  ${ABSTRACTO_SHADER_DIR}/light_pass.slang
  ${ABSTRACTO_SHADER_DIR}/pbr_pass.slang
  ${ABSTRACTO_SHADER_DIR}/tonemap_pass.slang
  ${ABSTRACTO_SHADER_DIR}/solid_transform_pass.slang
  ${ABSTRACTO_SHADER_DIR}/texture_pass.slang
  ${ABSTRACTO_SHADER_DIR}/debug_present_pass.slang
)
```

This allows the existing shader pipeline to generate:

```text
assets/shaders/triangle_pass.spv
```

## Step 3: Start `src/main.cpp` with Includes and Constants

Replace `src/main.cpp` and begin with the includes and constants:

```cpp
#include "backend/AppWindow.h"
#include "backend/BackendConfig.h"
#include "backend/VulkanBackend.h"
#include "renderable/Mesh.h"
#include "renderer/PassRenderer.h"
#include "renderer/PipelineSpec.h"
#include "renderer/SceneRenderPass.h"

#include <cstdlib>
#include <exception>
#include <iostream>
#include <memory>
#include <vector>

constexpr uint32_t WIDTH = 1280;
constexpr uint32_t HEIGHT = 720;
constexpr uint32_t MAX_FRAMES_IN_FLIGHT = 2;
const std::string ASSET_PATH = "assets";
```

## Step 4: Define a Custom Render Pass

Add a `TrianglePass` class that inherits from `SceneRenderPass`:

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
                .clearColor = {0.08f, 0.08f, 0.10f, 1.0f},
            }) {}
};
```

This pass is configured to:

- render color
- skip depth
- skip MSAA
- write directly to the swapchain

## Step 5: Create the Application Skeleton

Now add the app class and its main members:

```cpp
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
```

## Step 6: Add Window Initialization

Inside `TriangleApp`, add `initWindow()`:

```cpp
  void initWindow() {
    window.create(WIDTH, HEIGHT, "Triangle To Swapchain");
  }
```

## Step 7: Create the Triangle Mesh

Inside `TriangleApp`, start `initVulkan()` and initialize the backend plus triangle geometry:

```cpp
  void initVulkan() {
    backend.initialize(window, config);

    triangleMesh.setGeometry(
        {
            {{0.0f, -0.6f, 0.0f}, {1.0f, 0.2f, 0.2f}, {0.5f, 1.0f}},
            {{0.6f, 0.6f, 0.0f}, {0.2f, 1.0f, 0.2f}, {1.0f, 0.0f}},
            {{-0.6f, 0.6f, 0.0f}, {0.2f, 0.4f, 1.0f}, {0.0f, 0.0f}},
        },
        {0, 1, 2});

    triangleMesh.createVertexBuffer(commandContext(), deviceContext());
    triangleMesh.createIndexBuffer(commandContext(), deviceContext());
```

This uses the project's default `Vertex` layout.

## Step 8: Create and Register the Pass

Continue inside `initVulkan()` by creating the pass:

```cpp
    auto trianglePassLocal = std::make_unique<TrianglePass>(PipelineSpec{
        .shaderPath = ASSET_PATH + "/shaders/triangle_pass.spv",
        .cullMode = vk::CullModeFlagBits::eNone,
        .enableDepthTest = false,
        .enableDepthWrite = false,
    });

    trianglePass = trianglePassLocal.get();
    renderer.addPass(std::move(trianglePassLocal));
    renderer.initialize(deviceContext(), swapchainContext());
```

This tells the renderer to use your custom shader and pass.

## Step 9: Create the Render Item

Still inside `initVulkan()`, connect the mesh to the pass:

```cpp
    renderItems = {
        RenderItem{
            .mesh = &triangleMesh,
            .descriptorBindings = nullptr,
            .targetPass = trianglePass,
        },
    };
  }
```

This is the key routing step:

- `mesh = &triangleMesh`
- `targetPass = trianglePass`

That tells the renderer which pass should draw this mesh.

## Step 10: Record and Present Each Frame

Add `drawFrame()`:

```cpp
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

    const bool shouldRecreate = backend.endFrame(*frameState, window);
    if (shouldRecreate) {
      backend.recreateSwapchain(window);
      renderer.recreate(deviceContext(), swapchainContext());
    }
  }
```

Each frame does this:

1. acquire a swapchain image
2. record the pass
3. present the image

## Step 11: Add the Main Loop and Cleanup

Add the remaining app methods:

```cpp
  void mainLoop() {
    while (!window.shouldClose()) {
      window.pollEvents();
      drawFrame();
    }

    backend.waitIdle();
  }

  void cleanup() { window.destroy(); }
};
```

## Step 12: Add `main()`

Finish the file with:

```cpp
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

## Step 13: Build and Run

```bash
cmake -S . -B build
cmake --build build
./build/Abstracto
```

You should see:

![Abstracto Multi Color Triangle](https://raw.githubusercontent.com/MerliMejia/Abstracto/refs/heads/tutorial-triangle-to-swapchain/assets/gallery/multi-color-triangle.png)

If `slangc` is not installed, compile the shader manually:

```bash
slangc assets/shaders/triangle_pass.slang \
  -target spirv \
  -profile glsl_450 \
  -emit-spirv-directly \
  -o assets/shaders/triangle_pass.spv
```

Then build again.

## What You Built

You now have:

- one custom `SceneRenderPass`
- one triangle mesh
- one `RenderItem`
- one `PassRenderer`
- direct rendering to the swapchain

## Mental Model Recap

- `PassRenderer` owns and runs passes
- a pass decides where it renders
- meshes become `RenderItem`s
- `RenderItem.targetPass` routes a mesh to a specific pass

## What's next?

Check out the `tutorial-triangle-to-swapchain` branch for the full code example.

Next: [Animated Triangle with a Pass‐Owned Uniform or Push Constant](https://github.com/MerliMejia/Abstracto/wiki/Animated-Triangle-with-a-Pass%E2%80%90Owned-Uniform-or-Push-Constant)