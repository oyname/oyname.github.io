# Window

`engine::platform::IWindow` · `engine::platform::IPlatform`

Windows are created through a platform implementation. KROM provides
`platform::win32::Win32Platform` for native Windows builds and `platform::GLFWPlatform`
for GLFW builds. The rest of the engine only sees `IWindow` and `IPlatform`.

---

## Creating a window

```cpp
#include "platform/Win32Platform.hpp"
// or: #include "platform/GLFWPlatform.hpp"

platform::win32::Win32Platform platform;
if (!platform.Initialize())
    return -1;

platform::WindowDesc desc{};
desc.title      = "My App";
desc.width      = 1280u;
desc.height     = 720u;
desc.resizable  = true;
desc.windowMode = platform::WindowMode::Windowed;  // or Maximized / BorderlessWindowed / Fullscreen

platform::IWindow* window = platform.CreateWindow(desc);
```

When you use a renderer, pass the platform and the `WindowDesc` to
`renderer::PlatformRenderLoop::Initialize` instead — the loop creates the window itself
(see [Render Loop](../03_renderer/render_loop)).

---

## Event loop

```cpp
while (!window->ShouldClose()) {
    platform.PumpEvents();   // advances input (BeginFrame) and processes OS messages

    // use input, render, etc.
}

platform.Shutdown();
```

`PumpEvents` must be called once per frame before reading input state.

---

## WindowDesc fields

| Field | Default | Notes |
|---|---|---|
| `width` / `height` | `1280` / `720` | Client area size in pixels |
| `framebufferWidth` / `framebufferHeight` | `1280` / `720` | Initial framebuffer size |
| `title` | `"KROM Engine"` | Window title |
| `visible` | `true` | `false` creates a hidden window (e.g. shader warm-up runs) |
| `resizable` | `true` | Allow resize by the user |
| `decorated` | `true` | `false`: no OS frame and title bar — the app draws its own and marks the drag region with `SetCaptionArea` |
| `windowMode` | `Windowed` | `Windowed` / `Maximized` / `BorderlessWindowed` / `Fullscreen` |
| `monitor` | invalid | Monitor to open on; invalid = the platform decides (windowed windows are centered and shrunk to fit) |
| `vsync` | `true` | Present synchronization preference |

---

## IWindow methods

```cpp
window->GetWidth()              // current client width
window->GetHeight()             // current client height
window->GetFramebufferWidth()   // framebuffer width (accounts for DPI)
window->GetFramebufferHeight()
window->GetDPIScale()           // e.g. 1.5 on a 150% display
window->GetRefreshRateHz()      // 0 if unknown
window->GetNativeWindowHandle() // typed handle: Win32 HWND or GLFW window
window->GetBackendName()        // "Win32Window", "GLFWWindow", ...

window->Resize(width, height)
window->SetTitle("New Title")
window->SetResizable(true)
window->Maximize() / Minimize() / Restore()
window->IsWindowMaximized()
window->SetDecorated(false)     // IsDecorated() tells whether the platform could do it
window->SetCaptionArea(x, y, w, h)  // drag region of an undecorated window
window->RequestClose()
window->IsOpen()
window->ShouldClose()
window->ConsumeDroppedFiles()   // files dropped onto the window since the last call
```

State methods default to no-ops on platforms that do not support them.

---

## Monitors

```cpp
uint32_t w = 0, h = 0;
platform.GetPrimaryMonitorSize(w, h);        // 0/0 if not available

platform::MonitorRect monitor{};
if (platform.GetStartupMonitor(monitor))     // monitor under the mouse cursor
    desc.monitor = monitor;
```

---

## Headless window

For tests and server builds that do not render to a display:

```cpp
std::unique_ptr<platform::IWindow> headless = platform::CreateHeadlessWindow();
headless->Create(desc);
```

`HeadlessWindow` accepts the same `WindowDesc` and responds to `ShouldClose()` correctly
but never opens a real OS window. `NullPlatform` (`platform/NullPlatform.hpp`) is the
matching platform for tests.

---

## Timing

```cpp
double seconds = platform.GetTimeSeconds();
```

Returns monotonic time in seconds since the platform was created. Useful for computing
`deltaTime`:

```cpp
double prev = platform.GetTimeSeconds();
while (!window->ShouldClose()) {
    platform.PumpEvents();
    double now = platform.GetTimeSeconds();
    float dt   = static_cast<float>(now - prev);
    prev = now;
}
```

With the render loop, use a `platform::IPlatformTiming` such as `platform::StdTiming`
instead; `Tick` advances it every frame.
