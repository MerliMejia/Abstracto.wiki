This tutorial starts from the result of **Triangle to the Swapchain** on branch `tutorial-triangle-to-swapchain`.

Instead of building a new example from scratch, we will **modify the existing triangle** so it animates over time and uses `UniformSceneRenderPass` from `src/renderer/UniformSceneRenderPass.h`.

This is the cleanest next step because it introduces one of the renderer's real high-level abstractions without pulling in materials, textures, descriptor-heavy models, or G-buffer passes.

## Goal

By the end, you will have:

- a pass derived from `UniformSceneRenderPass`
- a pass-owned uniform buffer updated every frame
- an optional pass-owned push constant
- the same triangle, now animated in place

## What Changes from the Previous Tutorial

We are keeping:

- the same window setup
- the same swapchain presentation path
- the same triangle mesh
- the same `PassRenderer`
- the same `RenderItem` flow

We are changing:

- the pass base class
- the shader
- `src/main.cpp` so the pass receives elapsed time each frame

## Files You Will Touch

- `assets/shaders/triangle_pass.slang`
- `src/main.cpp`

## What `UniformSceneRenderPass` Gives You

`UniformSceneRenderPass<TUniform, TPush>` sits one level above `SceneRenderPass`.

It keeps the same mesh iteration and drawing behavior, but adds:

- one pass-owned uniform buffer per frame-in-flight
- automatic descriptor set allocation and binding for that uniform
- optional push constant support through the second template parameter

You implement the data by overriding:

- `buildUniformData(frameIndex)`
- `buildPushConstantData(frameIndex)` if you use push constants

For this tutorial:

- the uniform will animate the triangle transform
- the push constant will tint the triangle color

## Step 1: Replace the Shader

In the previous tutorial, `triangle_pass.slang` only forwarded vertex color directly to the screen.

Now we want:

- a uniform buffer for the animated transform
- a push constant for a simple color tint

Replace `assets/shaders/triangle_pass.slang` with:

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

struct TriangleUniformData {
    float4x4 transform;
};

struct TrianglePushConstant {
    float4 tint;
};

[[vk::binding(0, 0)]]
ConstantBuffer<TriangleUniformData> triangleUniforms;

[[vk::push_constant]]
ConstantBuffer<TrianglePushConstant> trianglePush;

[shader("vertex")]
VSOutput vertMain(VSInput input) {
    VSOutput output;
    output.position =
        mul(triangleUniforms.transform, float4(input.position, 1.0));
    output.color = input.color;
    return output;
}

[shader("fragment")]
float4 fragMain(VSOutput input) : SV_Target {
    return float4(input.color * trianglePush.tint.rgb, 1.0);
}
```

### Why `[[vk::binding(0, 0)]]`?

The shader's uniform binding has to match the descriptor layout created by the pass.

In this tutorial, `UniformSceneRenderPass` uses its default uniform location:

- descriptor set `0`
- binding `0`

So the shader declares:

```slang
[[vk::binding(0, 0)]]
ConstantBuffer<TriangleUniformData> triangleUniforms;
```

This is not arbitrary. It is the contract between the pass and the shader.

If you later override `uniformDescriptorSetIndex()` or
`uniformDescriptorBinding()` in your pass, the shader binding must change to
match.

### Why keep `uv` again?

The project's default `Vertex` format is still:

- `position`
- `color`
- `texCoord`

So we keep the same vertex layout and simply ignore `uv` in the shader.

## Step 2: No CMake Change Is Needed on This Branch

On this branch, `assets/shaders/triangle_pass.slang` is already part of `ABSTRACTO_SLANG_SOURCES`.

That means the same shader pipeline still generates:

```text
assets/shaders/triangle_pass.spv
```

We are replacing the contents of the shader, not adding a brand-new shader file.

## Step 3: Change the Pass Base Class

Open `src/main.cpp`.

Replace this include:

```cpp
#include "renderer/SceneRenderPass.h"
```

with this:

```cpp
#include "renderer/UniformSceneRenderPass.h"
```

Then add these includes because we are going to animate the pass over time:

```cpp
#include <chrono>
#include <cmath>
#include <glm/gtc/matrix_transform.hpp>
```

## Step 4: Add Pass-Owned Uniform and Push Types

Above your pass class, add two small data structs:

```cpp
struct TriangleUniformData {
  alignas(16) glm::mat4 transform{1.0f};
};

struct TrianglePushConstant {
  glm::vec4 tint{1.0f, 1.0f, 1.0f, 1.0f};
};
```

These map directly to the Slang structs with the same names.

In this tutorial:

- `TriangleUniformData` controls the triangle transform
- `TrianglePushConstant` controls a fragment tint

## Step 5: Convert `TrianglePass` to `UniformSceneRenderPass`

Replace the old `TrianglePass` with this:

```cpp
class TrianglePass
    : public UniformSceneRenderPass<TriangleUniformData,
                                    TrianglePushConstant> {
public:
  TrianglePass(PipelineSpec spec, uint32_t framesInFlight)
      : UniformSceneRenderPass(
            std::move(spec), framesInFlight,
            RasterPassAttachmentConfig{
                .useColorAttachment = true,
                .useDepthAttachment = false,
                .useMsaaColorAttachment = false,
                .resolveToSwapchain = false,
                .useSwapchainColorAttachment = true,
                .clearColor = {0.08f, 0.08f, 0.10f, 1.0f},
            }) {}

  void setElapsedTime(float seconds) { elapsedTimeSeconds = seconds; }

protected:
  TriangleUniformData buildUniformData(uint32_t) const override {
    const float angle = elapsedTimeSeconds;
    const float scale = 0.85f + 0.15f * std::sin(elapsedTimeSeconds * 2.0f);

    const glm::mat4 rotation =
        glm::rotate(glm::mat4(1.0f), angle, glm::vec3(0.0f, 0.0f, 1.0f));
    const glm::mat4 transform =
        glm::scale(rotation, glm::vec3(scale, scale, 1.0f));

    return TriangleUniformData{
        .transform = transform,
    };
  }

  TrianglePushConstant buildPushConstantData(uint32_t) const override {
    const float pulse = 0.6f + 0.4f * (0.5f + 0.5f * std::sin(elapsedTimeSeconds * 3.0f));

    return TrianglePushConstant{
        .tint = glm::vec4(1.0f, pulse, pulse, 1.0f),
    };
  }

private:
  float elapsedTimeSeconds = 0.0f;
};
```

## What Changed Here?

There are three important differences from the previous tutorial.

### 1. The pass now owns uniform data

`buildUniformData()` is called by `UniformSceneRenderPass` during recording.

You do not manually allocate:

- uniform buffers
- descriptor pools
- descriptor sets
- descriptor writes

That is the whole point of this abstraction.

### 2. The pass optionally owns push constant data too

Because we used:

```cpp
UniformSceneRenderPass<TriangleUniformData, TrianglePushConstant>
```

the pass also exposes a push constant payload.

If you wanted a uniform-only pass, you could use:

```cpp
UniformSceneRenderPass<TriangleUniformData>
```

and remove `buildPushConstantData()`.

### 3. Time is stored on the pass

`buildUniformData(frameIndex)` receives the frame index, not elapsed time.

So the app still needs to update the pass each frame with the current time.

That is why `TrianglePass` has:

```cpp
void setElapsedTime(float seconds)
```

## Step 6: Add a Start Time to the App

Inside `TriangleApp`, add a start time member:

```cpp
  const std::chrono::steady_clock::time_point startTime =
      std::chrono::steady_clock::now();
```

Place it with the other member fields, for example after:

```cpp
  TrianglePass *trianglePass = nullptr;
```

## Step 7: Pass `MAX_FRAMES_IN_FLIGHT` into the Pass Constructor

In the previous tutorial, the pass constructor only took `PipelineSpec`.

Now it also needs `framesInFlight`, because `UniformSceneRenderPass` allocates one uniform buffer per frame.

Change this:

```cpp
    auto trianglePassLocal = std::make_unique<TrianglePass>(PipelineSpec{
        .shaderPath = ASSET_PATH + "/shaders/triangle_pass.spv",
        .cullMode = vk::CullModeFlagBits::eNone,
        .enableDepthTest = false,
        .enableDepthWrite = false,
    });
```

to this:

```cpp
    auto trianglePassLocal = std::make_unique<TrianglePass>(
        PipelineSpec{
            .shaderPath = ASSET_PATH + "/shaders/triangle_pass.spv",
            .cullMode = vk::CullModeFlagBits::eNone,
            .enableDepthTest = false,
            .enableDepthWrite = false,
        },
        MAX_FRAMES_IN_FLIGHT);
```

## Step 8: Update the Pass Every Frame Before Recording

In `drawFrame()`, compute elapsed time and send it into the pass before calling `renderer.record(...)`.

Add this block just before `renderer.record(...)`:

```cpp
    const auto now = std::chrono::steady_clock::now();
    const float elapsedSeconds =
        std::chrono::duration<float>(now - startTime).count();

    trianglePass->setElapsedTime(elapsedSeconds);
```

That is the only new per-frame app-side responsibility.

The app provides the time.
The pass turns that time into uniform and push-constant data.
The renderer handles the binding and draw flow.

## Step 9: Final `src/main.cpp`

Here is the full final version for reference:

```cpp
#include "backend/AppWindow.h"
#include "backend/BackendConfig.h"
#include "backend/VulkanBackend.h"
#include "renderable/Mesh.h"
#include "renderer/PassRenderer.h"
#include "renderer/PipelineSpec.h"
#include "renderer/UniformSceneRenderPass.h"

#include <chrono>
#include <cmath>
#include <cstdlib>
#include <exception>
#include <glm/gtc/matrix_transform.hpp>
#include <iostream>
#include <memory>
#include <vector>

constexpr uint32_t WIDTH = 1280;
constexpr uint32_t HEIGHT = 720;
constexpr uint32_t MAX_FRAMES_IN_FLIGHT = 2;
const std::string ASSET_PATH = "assets";

struct TriangleUniformData {
  alignas(16) glm::mat4 transform{1.0f};
};

struct TrianglePushConstant {
  glm::vec4 tint{1.0f, 1.0f, 1.0f, 1.0f};
};

class TrianglePass
    : public UniformSceneRenderPass<TriangleUniformData,
                                    TrianglePushConstant> {
public:
  TrianglePass(PipelineSpec spec, uint32_t framesInFlight)
      : UniformSceneRenderPass(
            std::move(spec), framesInFlight,
            RasterPassAttachmentConfig{
                .useColorAttachment = true,
                .useDepthAttachment = false,
                .useMsaaColorAttachment = false,
                .resolveToSwapchain = false,
                .useSwapchainColorAttachment = true,
                .clearColor = {0.08f, 0.08f, 0.10f, 1.0f},
            }) {}

  void setElapsedTime(float seconds) { elapsedTimeSeconds = seconds; }

protected:
  TriangleUniformData buildUniformData(uint32_t) const override {
    const float angle = elapsedTimeSeconds;
    const float scale = 0.85f + 0.15f * std::sin(elapsedTimeSeconds * 2.0f);

    const glm::mat4 rotation =
        glm::rotate(glm::mat4(1.0f), angle, glm::vec3(0.0f, 0.0f, 1.0f));
    const glm::mat4 transform =
        glm::scale(rotation, glm::vec3(scale, scale, 1.0f));

    return TriangleUniformData{
        .transform = transform,
    };
  }

  TrianglePushConstant buildPushConstantData(uint32_t) const override {
    const float pulse = 0.6f + 0.4f * (0.5f + 0.5f * std::sin(elapsedTimeSeconds * 3.0f));

    return TrianglePushConstant{
        .tint = glm::vec4(1.0f, pulse, pulse, 1.0f),
    };
  }

private:
  float elapsedTimeSeconds = 0.0f;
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
      .appName = "Animated Triangle",
      .maxFramesInFlight = MAX_FRAMES_IN_FLIGHT,
  };

  PassRenderer renderer;
  VertexMesh triangleMesh;
  std::vector<RenderItem> renderItems;
  TrianglePass *trianglePass = nullptr;
  const std::chrono::steady_clock::time_point startTime =
      std::chrono::steady_clock::now();

  DeviceContext &deviceContext() { return backend.device(); }
  SwapchainContext &swapchainContext() { return backend.swapchain(); }
  CommandContext &commandContext() { return backend.commands(); }

  void initWindow() { window.create(WIDTH, HEIGHT, "Animated Triangle"); }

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

    auto trianglePassLocal = std::make_unique<TrianglePass>(
        PipelineSpec{
            .shaderPath = ASSET_PATH + "/shaders/triangle_pass.spv",
            .cullMode = vk::CullModeFlagBits::eNone,
            .enableDepthTest = false,
            .enableDepthWrite = false,
        },
        MAX_FRAMES_IN_FLIGHT);

    trianglePass = trianglePassLocal.get();
    renderer.addPass(std::move(trianglePassLocal));
    renderer.initialize(deviceContext(), swapchainContext());

    renderItems = {
        RenderItem{
            .mesh = &triangleMesh,
            .descriptorBindings = nullptr,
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

    const auto now = std::chrono::steady_clock::now();
    const float elapsedSeconds =
        std::chrono::duration<float>(now - startTime).count();

    trianglePass->setElapsedTime(elapsedSeconds);

    renderer.record(commandContext().commandBuffer(frameState->frameIndex),
                    swapchainContext(), renderItems, frameState->frameIndex,
                    frameState->imageIndex);

    const bool shouldRecreate = backend.endFrame(*frameState, window);
    if (shouldRecreate) {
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

## Step 10: Build and Run

```bash
cmake -S . -B build
cmake --build build
./build/Abstracto
```

You should see the triangle animated in both the transform and the colors:

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/9d1b2bba-186a-4dac-b078-da9f2724b5fc" />

If `slangc` is not installed, compile the shader manually:

```bash
slangc assets/shaders/triangle_pass.slang \
  -target spirv \
  -profile glsl_450 \
  -emit-spirv-directly \
  -o assets/shaders/triangle_pass.spv
```

Then build again.

## What Just Happened

### `UniformSceneRenderPass`

The pass still behaves like a scene pass:

- it filters `RenderItem`s
- it binds the mesh vertex and index buffers
- it issues indexed draws

But now it also:

- allocates one uniform buffer per frame
- writes new uniform data each frame
- binds that uniform automatically before drawing
- pushes the optional push constant automatically before drawing

### The App Is Still Simple

The app does not manage descriptor sets for the animation data.

It only does two things:

1. compute elapsed time
2. call `trianglePass->setElapsedTime(...)`

That is the high-level API value here.

Next: [Fullscreen Post‐Process over a Source Pass](https://github.com/MerliMejia/Abstracto/wiki/Fullscreen-Post%E2%80%90Process-over-a-Source-Pass)
