# Hello Window – Your First KROM Window

## Goal
Create a minimal window with an event loop using only the platform layer — no renderer.
For a window that already renders a scene, see [Quick Start](../08_wrapper/quick_start).

## Code Example
```cpp
#include "platform/Win32Platform.hpp"
// or: #include "platform/GLFWPlatform.hpp"  (engine::platform::GLFWPlatform)

using namespace engine::platform;

int main()
{
    win32::Win32Platform platform;
    if (!platform.Initialize())
        return -1;

    WindowDesc desc{};
    desc.title     = "Hello KROM";
    desc.width     = 1280;
    desc.height    = 720;
    desc.resizable = true;

    IWindow* window = platform.CreateWindow(desc);
    if (!window)
        return -2;

    IInput* input = platform.GetInput();

    while (!window->ShouldClose())
    {
        platform.PumpEvents();   // also calls input->BeginFrame()

        if (input && input->KeyHit(Key::Escape))
            window->RequestClose();

        // render logic
    }

    platform.Shutdown();
    return 0;
}
```

## Notes

- `PumpEvents()` advances the input frame (`BeginFrame`) **and** processes OS messages.
  Do not call `BeginFrame()` yourself afterwards — that would clear the key presses that
  were just delivered.
- `KeyHit` is true for exactly one frame per key press; `KeyDown` while the key is held.
- The window belongs to the platform; do not delete it.
- With a renderer you normally let `renderer::PlatformRenderLoop` create the window and
  pump events for you (see [Render Loop](../03_renderer/render_loop)).
