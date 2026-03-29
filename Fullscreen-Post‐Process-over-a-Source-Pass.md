# Editing Fullscreen Post‐Process over a Source Pass

This tutorial shows the next high-level rendering abstraction after a basic scene pass:

- one source pass that renders to an offscreen sampled image
- one `FullscreenRenderPass` that samples that image
- final presentation to the swapchain

To keep the example small, the fullscreen effect will do only two things:

- grayscale conversion
- a UV-based color gradient

## Goal

By the end, you will have:

1. a source pass derived from `SceneRenderPass`
2. an offscreen color attachment that can be sampled by another pass
3. a fullscreen pass derived from `FullscreenRenderPass`
4. a simple post-process that samples the first pass and presents to the swapchain

## Files You Will Touch

- `resources/shaders/offscreen_triangle_pass.slang`
- `resources/shaders/fullscreen_effect_pass.slang`
- `apps/module_examples/renderer/main.cpp`

## Step 1: Understand the two-pass structure

This tutorial uses two passes.

### Pass 1: source pass

This pass:

- draws a triangle
- renders into an offscreen color image
- marks that image as sampled

### Pass 2: fullscreen effect pass

This pass:

- samples the offscreen image from pass 1
- draws a fullscreen quad
- writes the final result to the swapchain

So the flow is:

1. triangle into offscreen texture
2. fullscreen quad samples that texture
3. fullscreen quad presents to the swapchain

## Step 2: Create the source-pass shader

Create `resources/shaders/offscreen_triangle_pass.slang`:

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

This shader is intentionally simple. It just draws the triangle colors into the offscreen image.

## Step 3: Create the fullscreen-effect shader

Create `resources/shaders/fullscreen_effect_pass.slang`:

```slang
struct VSInput {
  [[vk::location(0)]] float2 pos;
  [[vk::location(1)]] float2 uv;
};

struct VSOutput {
  float4 position : SV_Position;
  [[vk::location(0)]] float2 uv;
};

[[vk::binding(0, 0)]]
Texture2D sourceImage;

[[vk::binding(0, 0)]]
SamplerState sourceSampler;

[shader("vertex")]
VSOutput vertMain(VSInput input) {
  VSOutput output;
  output.position = float4(input.pos, 0.0, 1.0);
  output.uv = input.uv;
  return output;
}

[shader("fragment")]
float4 fragMain(VSOutput input) : SV_Target {
  float3 sourceColor = sourceImage.Sample(sourceSampler, input.uv).rgb;

  float grayscale = dot(sourceColor, float3(0.299, 0.587, 0.114));
  float3 gray = float3(grayscale, grayscale, grayscale);

  float3 gradient = float3(input.uv.x, input.uv.y, 1.0 - input.uv.x);

  float3 finalColor = lerp(gray, gradient, 0.35);
  return float4(finalColor, 1.0);
}
```

This shader does exactly the two effects we wanted:

- convert the source image to grayscale
- blend that grayscale result with a UV-based gradient

## Step 4: Replace the example entry point

Replace `apps/module_examples/renderer/main.cpp` with this:

```cpp
#include "renderer/backend/AppWindow.h"
#include "renderer/backend/BackendConfig.h"
#include "renderer/backend/CommandContext.h"
#include "renderer/backend/DeviceContext.h"
#include "renderer/backend/SwapchainContext.h"
#include "renderer/backend/VulkanBackend.h"
#include "renderer/core/FullscreenRenderPass.h"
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

class OffscreenTrianglePass : public SceneRenderPass {
public:
  explicit OffscreenTrianglePass(PipelineSpec spec)
      : SceneRenderPass(
            std::move(spec),
            RasterPassAttachmentConfig{
                .useColorAttachment = true,
                .useDepthAttachment = false,
                .useMsaaColorAttachment = false,
                .resolveToSwapchain = false,
                .useSwapchainColorAttachment = false,
                .colorAttachments = {{.name = "sceneColor",
                                      .format = RasterAttachmentFormat::RGBA8,
                                      .sampled = true,
                                      .clearColor = {0.05f, 0.05f, 0.08f, 1.0f}}},
            }) {}
};

class FullscreenEffectPass : public FullscreenRenderPass {
public:
  FullscreenEffectPass(PipelineSpec spec, uint32_t framesInFlight,
                       const RasterRenderPass *sourcePass = nullptr)
      : FullscreenRenderPass(
            std::move(spec), framesInFlight,
            RasterPassAttachmentConfig{
                .useColorAttachment = true,
                .useDepthAttachment = false,
                .useMsaaColorAttachment = false,
                .resolveToSwapchain = false,
                .useSwapchainColorAttachment = true,
            }),
        sourcePassRef(sourcePass) {}

  void setSourcePass(const RasterRenderPass &sourcePass) {
    sourcePassRef = &sourcePass;
  }

protected:
  std::vector<FullscreenImageInputBinding> imageInputBindings() const override {
    return {{.binding = 0}};
  }

  VertexInputLayoutSpec vertexInputLayout() const override {
    auto attrs = FullscreenVertex::getAttributeDescriptions();
    return VertexInputLayoutSpec{
        .bindings = {FullscreenVertex::getBindingDescription()},
        .attributes = {attrs.begin(), attrs.end()},
    };
  }

  std::vector<PassImageBinding>
  resolveImageBindings(const vk::raii::Sampler &sampler) const override {
    if (sourcePassRef == nullptr) {
      throw std::runtime_error("FullscreenEffectPass requires a source pass");
    }

    return {
        {.binding = 0, .resource = sourcePassRef->sampledColorOutput(sampler)},
    };
  }

private:
  const RasterRenderPass *sourcePassRef = nullptr;
};

class FullscreenPostProcessApp {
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
      .appName = "Fullscreen Post Process",
      .maxFramesInFlight = MAX_FRAMES_IN_FLIGHT,
  };

  PassRenderer renderer;
  VertexMesh triangleMesh;
  FullscreenMesh fullscreenQuad;
  std::vector<RenderItem> renderItems;
  OffscreenTrianglePass *sourcePass = nullptr;
  FullscreenEffectPass *effectPass = nullptr;

  DeviceContext &deviceContext() { return backend.device(); }
  SwapchainContext &swapchainContext() { return backend.swapchain(); }
  CommandContext &commandContext() { return backend.commands(); }

  void initWindow() {
    window.create(WINDOW_WIDTH, WINDOW_HEIGHT, "Fullscreen Post Process");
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

    fullscreenQuad = buildFullscreenQuadMesh();
    fullscreenQuad.createVertexBuffer(commandContext(), deviceContext());
    fullscreenQuad.createIndexBuffer(commandContext(), deviceContext());

    auto sourcePassLocal = std::make_unique<OffscreenTrianglePass>(PipelineSpec{
        .shaderPath = "resources/shaders/offscreen_triangle_pass.spv",
        .cullMode = vk::CullModeFlagBits::eNone,
        .enableDepthTest = false,
        .enableDepthWrite = false,
    });

    sourcePass = sourcePassLocal.get();

    auto effectPassLocal = std::make_unique<FullscreenEffectPass>(
        PipelineSpec{
            .shaderPath = "resources/shaders/fullscreen_effect_pass.spv",
            .cullMode = vk::CullModeFlagBits::eNone,
            .enableDepthTest = false,
            .enableDepthWrite = false,
        },
        MAX_FRAMES_IN_FLIGHT, sourcePass);

    effectPass = effectPassLocal.get();

    renderer.addPass(std::move(sourcePassLocal));
    renderer.addPass(std::move(effectPassLocal));
    renderer.initialize(deviceContext(), swapchainContext());

    renderItems = {
        RenderItem{
            .mesh = &triangleMesh,
            .targetPass = sourcePass,
        },
        RenderItem{
            .mesh = &fullscreenQuad,
            .targetPass = effectPass,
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
    FullscreenPostProcessApp app;
    app.run();
  } catch (const std::exception &e) {
    std::cerr << e.what() << std::endl;
    return EXIT_FAILURE;
  }

  return EXIT_SUCCESS;
}
```

## Step 5: Understand the source pass

The first pass is:

```cpp
class OffscreenTrianglePass : public SceneRenderPass
```

Its job is only to render a triangle into an offscreen image.

The important configuration is:

```cpp
RasterPassAttachmentConfig{
    .useColorAttachment = true,
    .useDepthAttachment = false,
    .useMsaaColorAttachment = false,
    .resolveToSwapchain = false,
    .useSwapchainColorAttachment = false,
    .colorAttachments = {{.name = "sceneColor",
                          .format = RasterAttachmentFormat::RGBA8,
                          .sampled = true}},
}
```

This means:

- do create a color attachment
- do not write to the swapchain
- do make that color attachment sampleable by another pass

That last part is the key. The image produced by this pass is not the final screen output. It becomes an input for the next pass.

## Step 6: Understand the fullscreen pass

The second pass is:

```cpp
class FullscreenEffectPass : public FullscreenRenderPass
```

Its job is:

- sample the offscreen image from the first pass
- draw a fullscreen quad
- write the final result to the swapchain

The important configuration is:

```cpp
RasterPassAttachmentConfig{
    .useColorAttachment = true,
    .useDepthAttachment = false,
    .useMsaaColorAttachment = false,
    .resolveToSwapchain = false,
    .useSwapchainColorAttachment = true,
}
```

This means the fullscreen pass is the presentation pass.

## Step 7: Declare the fullscreen sampled input

`FullscreenRenderPass` needs to know what sampled images it expects.

That is why the pass overrides:

```cpp
std::vector<FullscreenImageInputBinding> imageInputBindings() const override {
  return {{.binding = 0}};
}
```

This declares:

- one sampled image
- bound at descriptor binding `0`

## Step 8: Connect the source pass output to the fullscreen pass input

This is the most important method in the fullscreen pass:

```cpp
std::vector<PassImageBinding>
resolveImageBindings(const vk::raii::Sampler &sampler) const override {
  return {
      {.binding = 0, .resource = sourcePassRef->sampledColorOutput(sampler)},
  };
}
```

This is where the abstraction becomes useful.

You do not manually create descriptor sets for the fullscreen texture input. Instead:

1. the source pass exposes a sampled output
2. the fullscreen pass asks for that sampled output
3. `FullscreenRenderPass` internally builds and binds the descriptor set

That is the core idea of this abstraction.

## Step 9: Use the correct vertex layout for the fullscreen quad

The fullscreen pass is not drawing a normal `VertexMesh`.
It is drawing a `FullscreenMesh`.

That is why the pass overrides:

```cpp
VertexInputLayoutSpec vertexInputLayout() const override {
  auto attrs = FullscreenVertex::getAttributeDescriptions();
  return VertexInputLayoutSpec{
      .bindings = {FullscreenVertex::getBindingDescription()},
      .attributes = {attrs.begin(), attrs.end()},
  };
}
```

Without that override, the pass would use the default `Vertex` layout, which is wrong for the fullscreen quad.

## Step 10: Build the fullscreen quad

The source pass uses the triangle mesh:

```cpp
triangleMesh.setGeometry(...);
```

The fullscreen pass uses a helper:

```cpp
fullscreenQuad = buildFullscreenQuadMesh();
fullscreenQuad.createVertexBuffer(commandContext(), deviceContext());
fullscreenQuad.createIndexBuffer(commandContext(), deviceContext());
```

This gives you a ready-to-draw fullscreen quad with positions and UVs.

## Step 11: Add the passes in the correct order

The order matters:

```cpp
renderer.addPass(std::move(sourcePassLocal));
renderer.addPass(std::move(effectPassLocal));
```

Why?

Because the effect pass depends on the output of the source pass.

The source pass must render first.

## Step 12: Route the correct mesh to each pass

There are two `RenderItem`s:

```cpp
renderItems = {
    RenderItem{
        .mesh = &triangleMesh,
        .targetPass = sourcePass,
    },
    RenderItem{
        .mesh = &fullscreenQuad,
        .targetPass = effectPass,
    },
};
```

This is important:

- the triangle goes to the source pass
- the fullscreen quad goes to the fullscreen effect pass

So each pass draws different geometry.

## Step 13: Understand what happens each frame

Each frame:

1. the source pass renders the triangle into an offscreen sampled image
2. the fullscreen pass samples that image
3. the fullscreen quad applies grayscale + gradient
4. the result is written to the swapchain

This is the first example where one pass feeds another pass through a sampled image.

## Step 14: Build and run

```bash
cmake -S . -B build
cmake --build build -j4
./build/Abstracto
```

If `slangc` is not installed, compile the shaders manually:

```bash
slangc resources/shaders/offscreen_triangle_pass.slang \
  -target spirv \
  -profile glsl_450 \
  -emit-spirv-directly \
  -o resources/shaders/offscreen_triangle_pass.spv

slangc resources/shaders/fullscreen_effect_pass.slang \
  -target spirv \
  -profile glsl_450 \
  -emit-spirv-directly \
  -o resources/shaders/fullscreen_effect_pass.spv
```

Then build again.

## What you built

You now have:

- a source pass rendering to an offscreen sampled image
- a fullscreen pass derived from `FullscreenRenderPass`
- one sampled pass-to-pass image dependency
- a post-process that applies grayscale conversion and a UV-based gradient

## Mental model recap

- `SceneRenderPass` is good for drawing scene geometry
- `FullscreenRenderPass` is good for image-space post-processing
- one pass can expose a sampled output
- another pass can consume that output without manual descriptor plumbing in app code
- `PassRenderer` runs the whole chain in sequence

## What's next?

Well, this project already has a lot in it, and I’m just one guy who likes to draw stuff on the computer.

<details>
<summary>Click here to see all the features so far</summary>

- Vulkan window, device, swapchain, command-buffer, and frame-sync bootstrap
- Separated backend contexts for instance, surface, device, swapchain, commands, and synchronization
- Pass-based renderer architecture
- Reusable render-pass abstractions:
  - `RenderPass`
  - `RasterRenderPass`
  - `SceneRenderPass`
  - `UniformSceneRenderPass`
  - `FullscreenRenderPass`
- Pass chaining with `PassRenderer`
- Offscreen render targets that can be sampled by later passes
- Pass-owned uniform buffers
- Pass-owned sampled image bindings
- Optional push constants in passes
- Mesh GPU upload and draw submission through `RenderItem`
- Fullscreen quad mesh helper
- Texture loading and sampler abstractions
- Material descriptor bindings
- Image-based lighting resources and baking support
- Geometry pass
- Shadow pass
- Fullscreen lighting pass
- PBR pass
- Tonemap pass
- Debug present pass
- Debug overlay pass
- ImGui pass
- Renderer-side debug visualization for light markers
- Renderer-side skin palette bindings and skinning-related draw data
- Slang shader pipeline with checked-in SPIR-V outputs

</details>

I honestly don’t know exactly what I’ll build next, because this project is meant to be an isolated renderer that I can eventually just plug into another project. At some point, I’ll feel "done enough" with the renderer and move on to other parts of game development.

Physics is probably next.
