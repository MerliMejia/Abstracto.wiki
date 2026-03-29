# Animated Triangle with a Pass-Owned Uniform Buffer and Optional Push Constant

This tutorial builds directly on the triangle example, but now the pass owns its own per-frame GPU data.

You will make:

1. a pass derived from `UniformSceneRenderPass`
2. a pass-owned uniform buffer updated every frame
3. an optional pass-owned push constant
4. a triangle animated in both transform and color

## Goal

By the end, you will have a triangle that:

- rotates and scales over time
- changes its colors over time
- uses a pass-owned uniform buffer
- optionally uses a pass-owned push constant

## Files You Will Touch

- `resources/shaders/animated_triangle_pass.slang`
- `apps/module_examples/renderer/main.cpp`

## Step 1: Understand what `UniformSceneRenderPass` gives you

`UniformSceneRenderPass<TUniform, TPush>` is a higher-level render pass built on top of `SceneRenderPass`.

It gives you:

- one uniform buffer per frame in flight
- automatic descriptor set creation for that uniform buffer
- automatic binding of that uniform buffer before drawing
- optional push constant support

The two most important functions are:

- `buildUniformData(frameIndex)`
- `buildPushConstantData(frameIndex)`

That means your pass can generate GPU data every frame without the app manually managing descriptor sets.

## Step 2: Create the shader

Create `resources/shaders/animated_triangle_pass.slang`:

```slang
struct VSInput {
  [[vk::location(0)]] float3 pos;
  [[vk::location(1)]] float3 color;
  [[vk::location(2)]] float2 texCoord;
};

struct TriangleUniformData {
  float4x4 model;
  float4 colorA;
  float4 colorB;
  float colorMix;
  float3 padding;
};

struct TrianglePushConstant {
  float2 offset;
  float brightness;
  float padding;
};

[[vk::binding(0, 0)]]
ConstantBuffer<TriangleUniformData> passUniforms;

[[vk::push_constant]]
TrianglePushConstant passPush;

struct VSOutput {
  float4 position : SV_Position;
  [[vk::location(0)]] float3 color;
};

[shader("vertex")]
VSOutput vertMain(VSInput input) {
  VSOutput output;

  float4 position = mul(passUniforms.model, float4(input.pos, 1.0));
  position.xy += passPush.offset;
  output.position = position;

  float3 animatedColor =
      lerp(passUniforms.colorA.rgb, passUniforms.colorB.rgb,
           passUniforms.colorMix);

  output.color = input.color * animatedColor * passPush.brightness;
  return output;
}

[shader("fragment")]
float4 fragMain(VSOutput input) : SV_Target {
  return float4(input.color, 1.0);
}
```

## Step 3: Understand what the shader expects

This shader expects two kinds of data:

### Uniform buffer data

This is per-frame data owned by the pass:

- `model`
- `colorA`
- `colorB`
- `colorMix`

### Push constant data

This is small extra data also owned by the pass:

- `offset`
- `brightness`

In this tutorial:

- the uniform buffer controls rotation, scale, and color blending
- the push constant adds extra motion and brightness

## Step 4: Replace the example entry point

Replace `apps/module_examples/renderer/main.cpp` with this full example:

```cpp
#include "renderer/backend/AppWindow.h"
#include "renderer/backend/BackendConfig.h"
#include "renderer/backend/CommandContext.h"
#include "renderer/backend/DeviceContext.h"
#include "renderer/backend/SwapchainContext.h"
#include "renderer/backend/VulkanBackend.h"
#include "renderer/core/PassRenderer.h"
#include "renderer/core/PipelineSpec.h"
#include "renderer/core/UniformSceneRenderPass.h"
#include "renderer/resources/Mesh.h"
#include <chrono>
#include <cmath>
#include <cstdlib>
#include <exception>
#include <glm/gtc/matrix_transform.hpp>
#include <iostream>
#include <memory>
#include <vector>

namespace {

constexpr int WINDOW_WIDTH = 1280;
constexpr int WINDOW_HEIGHT = 720;
constexpr uint32_t MAX_FRAMES_IN_FLIGHT = 2;

struct TriangleUniformData {
  glm::mat4 model{1.0f};
  glm::vec4 colorA{1.0f, 0.4f, 0.3f, 1.0f};
  glm::vec4 colorB{0.3f, 0.6f, 1.0f, 1.0f};
  float colorMix = 0.0f;
  glm::vec3 padding{0.0f};
};

struct TrianglePushConstant {
  glm::vec2 offset{0.0f};
  float brightness = 1.0f;
  float padding = 0.0f;
};

class AnimatedTrianglePass
    : public UniformSceneRenderPass<TriangleUniformData, TrianglePushConstant> {
public:
  AnimatedTrianglePass(PipelineSpec spec, uint32_t framesInFlight)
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

  void setTime(float seconds) { elapsedSeconds = seconds; }

protected:
  TriangleUniformData buildUniformData(uint32_t) const override {
    const float angle = elapsedSeconds;
    const float scale = 0.85f + 0.15f * std::sin(elapsedSeconds * 2.0f);

    glm::mat4 model(1.0f);
    model = glm::rotate(model, angle, glm::vec3(0.0f, 0.0f, 1.0f));
    model = glm::scale(model, glm::vec3(scale, scale, 1.0f));

    return TriangleUniformData{
        .model = model,
        .colorA = glm::vec4(1.0f, 0.35f + 0.25f * std::sin(elapsedSeconds),
                            0.25f, 1.0f),
        .colorB = glm::vec4(0.2f, 0.45f, 1.0f, 1.0f),
        .colorMix = 0.5f + 0.5f * std::sin(elapsedSeconds * 3.0f),
    };
  }

  TrianglePushConstant buildPushConstantData(uint32_t) const override {
    return TrianglePushConstant{
        .offset =
            glm::vec2(0.15f * std::cos(elapsedSeconds * 1.4f),
                      0.10f * std::sin(elapsedSeconds * 1.8f)),
        .brightness = 0.85f + 0.15f * std::sin(elapsedSeconds * 4.0f),
    };
  }

  vk::ShaderStageFlags pushConstantShaderStages() const override {
    return vk::ShaderStageFlagBits::eVertex |
           vk::ShaderStageFlagBits::eFragment;
  }

private:
  float elapsedSeconds = 0.0f;
};

class AnimatedTriangleApp {
public:
  void run() {
    initWindow();
    initVulkan();
    startTime = std::chrono::steady_clock::now();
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
  AnimatedTrianglePass *trianglePass = nullptr;
  std::chrono::steady_clock::time_point startTime{};

  DeviceContext &deviceContext() { return backend.device(); }
  SwapchainContext &swapchainContext() { return backend.swapchain(); }
  CommandContext &commandContext() { return backend.commands(); }

  void initWindow() {
    window.create(WINDOW_WIDTH, WINDOW_HEIGHT,
                  "Animated Triangle With UniformSceneRenderPass");
  }

  void initVulkan() {
    backend.initialize(window, config);

    triangleMesh.setGeometry(
        {
            Vertex{{0.0f, -0.6f, 0.0f}, {1.0f, 0.5f, 0.4f}, {0.5f, 1.0f}},
            Vertex{{0.6f, 0.6f, 0.0f}, {0.4f, 1.0f, 0.5f}, {1.0f, 0.0f}},
            Vertex{{-0.6f, 0.6f, 0.0f}, {0.4f, 0.5f, 1.0f}, {0.0f, 0.0f}},
        },
        {0, 1, 2});

    triangleMesh.createVertexBuffer(commandContext(), deviceContext());
    triangleMesh.createIndexBuffer(commandContext(), deviceContext());

    auto trianglePassLocal =
        std::make_unique<AnimatedTrianglePass>(
            PipelineSpec{
                .shaderPath = "resources/shaders/animated_triangle_pass.spv",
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
            .targetPass = trianglePass,
        },
    };
  }

  void drawFrame() {
    const auto now = std::chrono::steady_clock::now();
    const float elapsedSeconds =
        std::chrono::duration<float>(now - startTime).count();

    trianglePass->setTime(elapsedSeconds);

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
    AnimatedTriangleApp app;
    app.run();
  } catch (const std::exception &e) {
    std::cerr << e.what() << std::endl;
    return EXIT_FAILURE;
  }

  return EXIT_SUCCESS;
}
```

## Step 5: Understand the uniform struct

This struct is the data written into the pass-owned uniform buffer every frame:

```cpp
struct TriangleUniformData {
  glm::mat4 model{1.0f};
  glm::vec4 colorA{1.0f, 0.4f, 0.3f, 1.0f};
  glm::vec4 colorB{0.3f, 0.6f, 1.0f, 1.0f};
  float colorMix = 0.0f;
  glm::vec3 padding{0.0f};
};
```

It controls:

- the transform of the triangle
- the first animation color
- the second animation color
- the blend factor between those colors

## Step 6: Understand the optional push constant struct

This struct is the extra small GPU payload:

```cpp
struct TrianglePushConstant {
  glm::vec2 offset{0.0f};
  float brightness = 1.0f;
  float padding = 0.0f;
};
```

It controls:

- extra XY motion
- extra brightness animation

This is optional because the tutorial would still work using only the uniform buffer.

## Step 7: Derive the pass from `UniformSceneRenderPass`

This is the key line:

```cpp
class AnimatedTrianglePass
    : public UniformSceneRenderPass<TriangleUniformData, TrianglePushConstant>
```

That means:

- the pass owns `TriangleUniformData`
- the pass optionally owns `TrianglePushConstant`

If you only wanted a uniform buffer and no push constant, you would write:

```cpp
class AnimatedTrianglePass
    : public UniformSceneRenderPass<TriangleUniformData>
```

## Step 8: Configure the pass attachments

The constructor chooses how the pass renders:

```cpp
AnimatedTrianglePass(PipelineSpec spec, uint32_t framesInFlight)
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
```

That means:

- color output only
- no depth
- no MSAA
- direct swapchain output

So this is still a minimal renderer example.

## Step 9: Update the pass state every frame

The app only gives the pass one high-level value:

```cpp
trianglePass->setTime(elapsedSeconds);
```

The pass stores that time and uses it to build GPU data.

This is a good pattern because the app does not need to know anything about descriptor sets or uniform buffers.

## Step 10: Build the per-frame uniform data

This is where the pass computes transform and color animation:

```cpp
TriangleUniformData buildUniformData(uint32_t) const override {
  const float angle = elapsedSeconds;
  const float scale = 0.85f + 0.15f * std::sin(elapsedSeconds * 2.0f);

  glm::mat4 model(1.0f);
  model = glm::rotate(model, angle, glm::vec3(0.0f, 0.0f, 1.0f));
  model = glm::scale(model, glm::vec3(scale, scale, 1.0f));

  return TriangleUniformData{
      .model = model,
      .colorA = glm::vec4(1.0f, 0.35f + 0.25f * std::sin(elapsedSeconds),
                          0.25f, 1.0f),
      .colorB = glm::vec4(0.2f, 0.45f, 1.0f, 1.0f),
      .colorMix = 0.5f + 0.5f * std::sin(elapsedSeconds * 3.0f),
  };
}
```

This does two things:

- animates transform with rotation and scale
- animates colors with a time-based blend

## Step 11: Build the optional push constant data

This is where the pass computes extra motion and brightness:

```cpp
TrianglePushConstant buildPushConstantData(uint32_t) const override {
  return TrianglePushConstant{
      .offset =
          glm::vec2(0.15f * std::cos(elapsedSeconds * 1.4f),
                    0.10f * std::sin(elapsedSeconds * 1.8f)),
      .brightness = 0.85f + 0.15f * std::sin(elapsedSeconds * 4.0f),
  };
}
```

This adds another layer of animation without changing the mesh itself.

## Step 12: Tell the pass which shader stages use the push constant

Because the push constant is used in both vertex and fragment stages, override this:

```cpp
vk::ShaderStageFlags pushConstantShaderStages() const override {
  return vk::ShaderStageFlagBits::eVertex |
         vk::ShaderStageFlagBits::eFragment;
}
```

Without this, the default stage set might not match your shader usage.

## Step 13: Create the triangle mesh

The mesh is still a normal `VertexMesh`:

```cpp
triangleMesh.setGeometry(
    {
        Vertex{{0.0f, -0.6f, 0.0f}, {1.0f, 0.5f, 0.4f}, {0.5f, 1.0f}},
        Vertex{{0.6f, 0.6f, 0.0f}, {0.4f, 1.0f, 0.5f}, {1.0f, 0.0f}},
        Vertex{{-0.6f, 0.6f, 0.0f}, {0.4f, 0.5f, 1.0f}, {0.0f, 0.0f}},
    },
    {0, 1, 2});
```

Then upload it:

```cpp
triangleMesh.createVertexBuffer(commandContext(), deviceContext());
triangleMesh.createIndexBuffer(commandContext(), deviceContext());
```

## Step 14: Add the pass to the renderer

Create the pass:

```cpp
auto trianglePassLocal =
    std::make_unique<AnimatedTrianglePass>(
        PipelineSpec{
            .shaderPath = "resources/shaders/animated_triangle_pass.spv",
            .cullMode = vk::CullModeFlagBits::eNone,
            .enableDepthTest = false,
            .enableDepthWrite = false,
        },
        MAX_FRAMES_IN_FLIGHT);
```

Then register it:

```cpp
trianglePass = trianglePassLocal.get();
renderer.addPass(std::move(trianglePassLocal));
renderer.initialize(deviceContext(), swapchainContext());
```

## Step 15: Route the mesh into the pass

Create the render item:

```cpp
renderItems = {
    RenderItem{
        .mesh = &triangleMesh,
        .targetPass = trianglePass,
    },
};
```

This is what tells the renderer:

- draw this mesh
- in this pass

## Step 16: Understand what happens each frame

Each frame does this:

1. measure elapsed time
2. update the pass with `setTime()`
3. acquire a swapchain image
4. let `PassRenderer` record the pass
5. submit and present
6. recreate swapchain and passes if needed

The important part is that you never manually update a Vulkan uniform buffer in app code. The pass does that internally through `buildUniformData()`.

## Step 17: Build and run

```bash
cmake -S . -B build
cmake --build build -j4
./build/Abstracto
```

If `slangc` is not installed, compile the shader manually:

```bash
slangc resources/shaders/animated_triangle_pass.slang \
  -target spirv \
  -profile glsl_450 \
  -emit-spirv-directly \
  -o resources/shaders/animated_triangle_pass.spv
```

Then build again.

## Step 18: Remove the push constant if you want the simpler version

If you want the tutorial to show only the pass-owned uniform buffer, do this:

1. change the pass type to `UniformSceneRenderPass<TriangleUniformData>`
2. delete `TrianglePushConstant`
3. delete `buildPushConstantData()`
4. delete `pushConstantShaderStages()`
5. remove the push constant block from the shader
6. remove `passPush.offset` and `passPush.brightness` from the shader logic

The transform and color animation will still work because they already live in the uniform buffer.

## What you built

You now have:

- a pass derived from `UniformSceneRenderPass`
- a pass-owned uniform buffer updated every frame
- an optional pass-owned push constant
- a triangle animated in both transform and color

## Mental model recap

- `SceneRenderPass` knows how to draw `RenderItem`s
- `UniformSceneRenderPass` adds pass-owned uniform-buffer management
- the app gives the pass high-level state like time
- the pass turns that into GPU data every frame
- `PassRenderer` just runs the pass chain

Next: [Fullscreen Post‐Process over a Source Pass](https://github.com/MerliMejia/Abstracto/wiki/Fullscreen-Post%E2%80%90Process-over-a-Source-Pass)
