This tutorial starts from branch `tutorial-animated-triangle-to-swapchain`.

We already have:

- an animated `TrianglePass`
- one triangle mesh
- one `PassRenderer`
- direct rendering to the swapchain

Now we want the next high-level rendering abstraction:

- a `FullscreenRenderPass`
- one source pass that renders to an offscreen sampled image
- one fullscreen pass that samples that image and presents to the swapchain

To keep the example small, the fullscreen effect will be intentionally simple:

- grayscale conversion
- a UV-based color gradient

That is enough to teach the pass model without pulling in HDR, PBR, tone mapping, or material systems.

## Goal

By the end, you will have:

- the existing `TrianglePass`, reused as the source pass
- a new `PostProcessPass` derived from `FullscreenRenderPass`
- a fullscreen quad mesh
- two render passes recorded in order every frame

## Files You Will Touch

- `assets/shaders/post_process_pass.slang`
- `CMakeLists.txt`
- `src/main.cpp`

## What Changes from the Previous Tutorial

We are keeping:

- the animated triangle shader
- the animated triangle pass class
- the time update flow
- the triangle mesh and render item

We are changing:

- `TrianglePass` so it renders to an offscreen sampled color attachment instead of the swapchain
- the renderer setup so it runs two passes
- the render item list so it includes a fullscreen quad

## Why This Tutorial Matters

`UniformSceneRenderPass` taught pass-owned data.

`FullscreenRenderPass` teaches a different idea:

- a pass can consume the output of another pass
- the fullscreen pass still participates in the same `PassRenderer` flow
- a fullscreen effect is still just a render pass plus a routed `RenderItem`

That is one of the renderer's main top-level patterns.

## Step 1: Add a Fullscreen Shader

Create `assets/shaders/post_process_pass.slang`:

```slang
struct VSInput {
    [[vk::location(0)]] float3 position;
    [[vk::location(1)]] float2 uv;
};

struct VSOutput {
    float4 position : SV_Position;
    [[vk::location(0)]] float2 uv;
};

[[vk::binding(0, 0)]]
Sampler2D sourceColor;

[shader("vertex")]
VSOutput vertMain(VSInput input) {
    VSOutput output;
    output.position = float4(input.position, 1.0);
    output.uv = input.uv;
    return output;
}

[shader("fragment")]
float4 fragMain(VSOutput input) : SV_Target {
    float3 source = sourceColor.Sample(input.uv).rgb;

    float luminance = dot(source, float3(0.299, 0.587, 0.114));
    float3 grayscale = luminance.xxx;

    float3 gradient = float3(input.uv.x, input.uv.y, 1.0 - input.uv.x);
    float3 finalColor = lerp(grayscale, gradient, 0.25);

    return float4(finalColor, 1.0);
}
```

## What This Shader Does

The vertex stage:

- passes fullscreen positions through directly
- forwards UVs to the fragment shader

The fragment stage:

- samples the source pass color
- converts it to grayscale
- mixes in a UV gradient

This is deliberately minimal. The point is to teach source-pass sampling, not complicated image processing.

## Step 2: Add the Shader to CMake

In `CMakeLists.txt`, add the new shader to `ABSTRACTO_SLANG_SOURCES`:

```cmake
${ABSTRACTO_SHADER_DIR}/post_process_pass.slang
```

Example:

```cmake
set(ABSTRACTO_SLANG_SOURCES
  ${ABSTRACTO_SHADER_DIR}/test_pass.slang
  ${ABSTRACTO_SHADER_DIR}/debug_gbuffer_pass.slang
  ${ABSTRACTO_SHADER_DIR}/geometry_pass.slang
  ${ABSTRACTO_SHADER_DIR}/light_pass.slang
  ${ABSTRACTO_SHADER_DIR}/pbr_pass.slang
  ${ABSTRACTO_SHADER_DIR}/tonemap_pass.slang
  ${ABSTRACTO_SHADER_DIR}/solid_transform_pass.slang
  ${ABSTRACTO_SHADER_DIR}/texture_pass.slang
  ${ABSTRACTO_SHADER_DIR}/debug_present_pass.slang
  ${ABSTRACTO_SHADER_DIR}/triangle_pass.slang
  ${ABSTRACTO_SHADER_DIR}/post_process_pass.slang
)
```

This allows CMake to generate:

```text
assets/shaders/post_process_pass.spv
```

## Step 3: Change `TrianglePass` to Render Offscreen

Right now, `TrianglePass` presents directly to the swapchain.

That will not work for a post-process chain, because the fullscreen pass needs a sampled texture input.

So we will keep the same pass class, but change its attachment config from:

- swapchain output

to:

- sampled offscreen color output

In `src/main.cpp`, update the `TrianglePass` constructor to this:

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
                .useSwapchainColorAttachment = false,
                .colorAttachments = {{
                    .name = "triangleColor",
                    .format = RasterAttachmentFormat::RGBA8,
                    .sampled = true,
                    .clearColor = {0.08f, 0.08f, 0.10f, 1.0f},
                }},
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
    const float pulse =
        0.6f + 0.4f * (0.5f + 0.5f * std::sin(elapsedTimeSeconds * 3.0f));

    return TrianglePushConstant{
        .tint = glm::vec4(1.0f, pulse, pulse, 1.0f),
    };
  }

private:
  float elapsedTimeSeconds = 0.0f;
};
```

## Why This Change Is Required

`FullscreenRenderPass` does not sample the swapchain directly.

It samples a source pass through `sampledColorOutput(...)`.

That means the source pass must expose:

- an offscreen color attachment
- marked as sampled

That is why we changed:

- `.useSwapchainColorAttachment = false`
- `.colorAttachments = ...`
- `.sampled = true`

## Step 4: Add `FullscreenRenderPass`

In `src/main.cpp`, add this include:

```cpp
#include "renderer/FullscreenRenderPass.h"
```

You should also add:

```cpp
#include <stdexcept>
```

because the fullscreen pass validates that it has a source pass before recording.

## Step 5: Add a New `PostProcessPass`

Below `TrianglePass`, add a new fullscreen pass:

```cpp
class PostProcessPass : public FullscreenRenderPass {
public:
  PostProcessPass(PipelineSpec spec, uint32_t framesInFlight,
                  const RasterRenderPass *sourcePass = nullptr)
      : FullscreenRenderPass(
            std::move(spec), framesInFlight,
            RasterPassAttachmentConfig{
                .useColorAttachment = true,
                .useDepthAttachment = false,
                .useMsaaColorAttachment = false,
                .resolveToSwapchain = false,
                .useSwapchainColorAttachment = true,
                .clearColor = {0.02f, 0.02f, 0.02f, 1.0f},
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
    validateSourcePass();

    return {
        {.binding = 0, .resource = sourcePassRef->sampledColorOutput(sampler)},
    };
  }

private:
  const RasterRenderPass *sourcePassRef = nullptr;

  void validateSourcePass() const {
    if (sourcePassRef == nullptr) {
      throw std::runtime_error("PostProcessPass requires a source pass");
    }
  }
};
```

## What This Pass Owns

`PostProcessPass` does not own:

- mesh animation data
- material data
- per-object descriptors

It only owns the logic needed to:

1. declare which sampled images it expects
2. resolve those images from a source pass
3. draw a fullscreen mesh using a fullscreen shader

That is the main abstraction `FullscreenRenderPass` is meant to teach.

## Step 6: Add a Fullscreen Quad Mesh

Inside `TriangleApp`, add a fullscreen quad mesh member:

```cpp
  FullscreenMesh fullscreenQuadMesh;
```

Also add a pointer for the new pass:

```cpp
  PostProcessPass *postProcessPass = nullptr;
```

So the relevant members become:

```cpp
  PassRenderer renderer;
  VertexMesh triangleMesh;
  FullscreenMesh fullscreenQuadMesh;
  std::vector<RenderItem> renderItems;
  TrianglePass *trianglePass = nullptr;
  PostProcessPass *postProcessPass = nullptr;
```

## Step 7: Build the Fullscreen Quad

In `initVulkan()`, after creating the triangle mesh, build the fullscreen quad:

```cpp
    fullscreenQuadMesh = buildFullscreenQuadMesh();
    fullscreenQuadMesh.createVertexBuffer(commandContext(), deviceContext());
    fullscreenQuadMesh.createIndexBuffer(commandContext(), deviceContext());
```

This gives the fullscreen pass something to draw.

## Step 8: Create Both Passes in Order

Still inside `initVulkan()`, keep the `TrianglePass` creation, but then create the post-process pass after it:

```cpp
    auto trianglePassLocal = std::make_unique<TrianglePass>(
        PipelineSpec{
            .shaderPath = ASSET_PATH + "/shaders/triangle_pass.spv",
            .cullMode = vk::CullModeFlagBits::eNone,
            .enableDepthTest = false,
            .enableDepthWrite = false,
        },
        MAX_FRAMES_IN_FLIGHT);

    trianglePass = trianglePassLocal.get();

    auto postProcessPassLocal = std::make_unique<PostProcessPass>(
        PipelineSpec{
            .shaderPath = ASSET_PATH + "/shaders/post_process_pass.spv",
            .cullMode = vk::CullModeFlagBits::eNone,
            .enableDepthTest = false,
            .enableDepthWrite = false,
        },
        MAX_FRAMES_IN_FLIGHT, trianglePass);

    postProcessPass = postProcessPassLocal.get();

    renderer.addPass(std::move(trianglePassLocal));
    renderer.addPass(std::move(postProcessPassLocal));
    renderer.initialize(deviceContext(), swapchainContext());
```

## Why the Order Matters

The pass order inside `PassRenderer` is the frame order.

So the renderer must do:

1. record `TrianglePass`
2. record `PostProcessPass`

That is why the source pass is added first.

## Step 9: Add a Second `RenderItem`

The triangle still needs one render item.

But the fullscreen pass also needs one render item, using the fullscreen quad mesh.

Replace the old single-item list with:

```cpp
    renderItems = {
        RenderItem{
            .mesh = &triangleMesh,
            .descriptorBindings = nullptr,
            .targetPass = trianglePass,
        },
        RenderItem{
            .mesh = &fullscreenQuadMesh,
            .descriptorBindings = nullptr,
            .targetPass = postProcessPass,
        },
    };
```

This is an important part of the top-level mental model:

- the triangle render item goes only to `TrianglePass`
- the fullscreen quad render item goes only to `PostProcessPass`

Both are still just `RenderItem`s routed by `targetPass`.

## Step 10: Keep the Existing Time Update

The animated triangle pass still needs elapsed time each frame.

So keep this in `drawFrame()` before `renderer.record(...)`:

```cpp
    const auto now = std::chrono::steady_clock::now();
    const float elapsedSeconds =
        std::chrono::duration<float>(now - startTime).count();

    trianglePass->setElapsedTime(elapsedSeconds);
```

Nothing extra is needed for the fullscreen pass because it has no uniforms or push constants in this example.

## Step 11: Build and Run

```bash
cmake -S . -B build
cmake --build build
./build/Abstracto
```

You should see a grayed animated triangle with a full-screen multi-colored background:

![post-processing-triangle](https://github.com/user-attachments/assets/e8e44f7a-b1e5-400e-a651-f7def39041df)

If `slangc` is not installed, compile the new shader manually:

```bash
slangc assets/shaders/post_process_pass.slang \
  -target spirv \
  -profile glsl_450 \
  -emit-spirv-directly \
  -o assets/shaders/post_process_pass.spv
```

Then build again.

## What Just Happened

### `TrianglePass` Became a Source Pass

The triangle pass still draws the animated mesh.

But it no longer presents directly.

Instead, it writes to a sampled offscreen color image that later passes can consume.

### `PostProcessPass` Is a Consumer Pass

The fullscreen pass:

- resolves one sampled image from a source pass
- binds that image automatically through `FullscreenRenderPass`
- draws a fullscreen quad
- writes the final result to the swapchain

### `PassRenderer` Still Owns the Whole Frame

The frame flow is now:

1. acquire swapchain image
2. record `TrianglePass`
3. record `PostProcessPass`
4. present

That is the key mental model.

### Full code

Check out the branch: `tutorial-fullscreen-post-process`.

## What's next?

Well, this project already has a lot in it, and I’m just one guy who likes to draw stuff on the computer.

<details>
<summary>Click here to see all the features so far</summary>

- Vulkan backend with windowing, swapchain management, command submission, and frame sync
- High-level render-pass abstractions like `SceneRenderPass`, `UniformSceneRenderPass`, and `FullscreenRenderPass`
- A pass graph driven by `PassRenderer`
- Direct swapchain rendering and offscreen sampled render targets
- Slang shader compilation to SPIR-V
- Mesh support for the default vertex format and fullscreen quads
- OBJ and glTF model loading
- Material and texture binding
- Geometry / G-buffer rendering
- Fullscreen lighting, PBR, tone mapping, and debug presentation passes
- Push constants and pass-owned uniform buffers
- HDR environment lighting with baked IBL resources
- Environment, irradiance, and prefiltered cubemaps plus BRDF LUT support
- Cubemap, texture, and sampler utilities
- ImGui tooling for materials, lighting, tonemapping, transforms, camera, and output debugging
- A growing set of sample assets and tutorial-sized examples

</details>

The `main` branch will always keep a `main.cpp` that acts like a real app using the renderer and showcasing the latest features, so if you want to learn more about how everything works, the best thing to do is read that file and then follow the abstractions downward until you feel satisfied with your understanding.

I honestly don’t know exactly what I’ll build next, because this project is meant to be an isolated renderer that I can eventually just plug into another project. At some point I’ll feel "done enough" with the renderer and move on to other parts of game development.

Physics is probably next.
