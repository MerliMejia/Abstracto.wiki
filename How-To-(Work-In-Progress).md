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
You can check out to this branch `example-minimal-code` to run this example.

## Abstraction layers

Abstracto is designed as a collection of abstractions, not as a rigid framework. That means you can use whichever layer is most convenient for your needs. You can stay very low-level and control things manually, or you can build on the higher-level systems and let them organize more of the renderer for you.

### Why this matters
Because the project is built as a stack of abstractions, you are not forced into one single way of working. You can use the exact layer that makes sense for your problem.

Take a look at [this page](https://github.com/MerliMejia/Abstracto/wiki/Current-abstractions-in-the-project) for a full list of all the abstraction layers and how to use them.

## Where Abstracto really shines

The highest abstraction layer is where the project really shines: the render pass system.

That is the point where Vulkan stops feeling like a pile of disconnected moving parts and starts feeling like a renderer with structure. Instead of thinking only about devices, command buffers, and synchronization, you can think in terms of rendering stages, inputs, outputs, and responsibilities.

That is also the next step: in the following section, we will see this layer in action by showing how to create render passes. [Triangle to the Swapchain Tutorial](https://github.com/MerliMejia/Abstracto/wiki/Triangle-to-the-Swapchain-Tutorial)
