# Input

`engine::platform::IInput`

Instance-based input abstraction. All state is owned by the `IInput` object — there is no
global input state. `BeginFrame()` advances the edge-triggered state (`KeyHit`,
`KeyReleased`, mouse button hit/released) once per frame.

---

## Accessing input

```cpp
platform::IInput* input = platform.GetInput();   // or loop.GetInput()
```

The platform owns the `IInput` lifetime. Do not delete the returned pointer.

In scripts you do not touch `IInput` at all — use the input functions of the
`IScriptContext` (`ctx.KeyDown`, `ctx.KeyHit`, `ctx.Axis`, …). With `krom.h` use
`Krom::KeyDown`, `Krom::KeyHit`, ….

---

## Frame update

```cpp
while (!window->ShouldClose()) {
    platform.PumpEvents();   // calls input->BeginFrame(), then feeds OS events into IInput

    // query input here
}
```

`PumpEvents` first calls `BeginFrame()` (clearing last frame's edges) and then delivers
the new OS events, so `KeyHit` and `KeyReleased` fire for exactly one frame per event.
**Do not call `BeginFrame()` again after `PumpEvents()`** — it would clear the presses
that were just delivered. `PlatformRenderLoop::Tick` pumps events for you.

---

## Keyboard

```cpp
// Held down
bool running = input->KeyDown(Key::LeftShift);

// Pressed this frame (rising edge)
if (input->KeyHit(Key::Space))
    Jump();

// Released this frame (falling edge)
if (input->KeyReleased(Key::E))
    CloseInventory();
```

`IsKeyPressed(key)` is an alias for `KeyDown(key)`.

Common keys: `Key::A`–`Key::Z`, `Key::Num0`–`Key::Num9`, `Key::F1`–`Key::F12`,
`Key::Escape`, `Key::Space`, `Key::Enter`, `Key::Left`, `Key::Right`, `Key::Up`, `Key::Down`.

> In the editor, `F12` is taken by the Windows debugger break; editor shortcuts avoid it.

---

## Mouse

```cpp
// Button state
bool firing = input->MouseButtonDown(MouseButton::Left);
if (input->MouseButtonHit(MouseButton::Right))
    OpenContextMenu();

// Position and delta
int32_t x  = input->MouseX();
int32_t y  = input->MouseY();
int32_t dx = input->MouseDeltaX();
int32_t dy = input->MouseDeltaY();
platform::MousePosition p = input->GetMousePosition();   // double x, y

// Scroll
float scroll = input->MouseScrollDelta();
```

`IsMouseButtonPressed(button)` is an alias for `MouseButtonDown(button)`.

---

## Cursor mode

```cpp
input->SetCursorMode(/*captured=*/true, /*hidden=*/true);
```

Captured mode locks the cursor to the window and provides raw deltas — useful for
first-person camera control.

---

## Gamepad

```cpp
if (input->GamepadDown(platform::GamepadButton::South))   // A on Xbox layout
    Jump();
```

Buttons: `South`, `East`, `West`, `North`, `LeftBumper`, `RightBumper`, `Back`, `Start`,
`LeftStick`, `RightStick`, `DpadUp`, `DpadRight`, `DpadDown`, `DpadLeft`. Platforms without
gamepad support return `false`.

---

## Event polling

For cases that need every individual event (text input, replay recording):

```cpp
platform::InputEvent ev{};
while (input->PollEvent(ev)) {
    if (ev.type == platform::InputEventType::Key) {
        // ev.key.key, ev.key.pressed, ev.key.repeat
    }
}
```

`InputEventType`: `Key`, `MouseButton`, `MouseMove`, `MouseScroll` (with the matching
`ev.key`, `ev.mouseButton`, `ev.mouseMove`, `ev.mouseScroll` payloads). Platforms that do
not queue events return `false` right away.

---

## Key reference

```cpp
enum class Key : uint16_t {
    Unknown,
    Escape, Space, Enter, Tab, Backspace,
    LeftShift, RightShift, LeftCtrl, RightCtrl, LeftAlt, RightAlt,
    Left, Right, Up, Down,
    Home, End, PageUp, PageDown, Insert, Delete,
    A–Z,  Num0–Num9,
    Plus, Minus, Equals,
    F1–F12,
    Count
};

enum class MouseButton : uint8_t {
    Left, Right, Middle, X1, X2, Count
};
```
