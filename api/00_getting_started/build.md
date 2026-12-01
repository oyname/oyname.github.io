# KROM Engine: CMake, Build, and Setup

## Overview

KROM Engine uses CMake to organize and build the project.

The engine is split into separate modules instead of being built as one large block. That makes it easier to maintain platform layers, renderer backends, rendering features and gameplay systems without mixing everything together.

In practice, the build setup is based on these parts:

- `engine_core` for the shared engine systems
- a platform layer: `engine_platform_win32` or `engine_platform_glfw`
- a renderer backend: `engine_dx11` or `engine_vulkan` (plus `engine_null` for tests)
- feature and gameplay AddOns such as `engine_forward`, `engine_shadow`, `engine_physics`
- the wrapper layer `engine_krom_wrapper_win32` / `engine_krom_wrapper_glfw` (`krom.h`)
- applications: examples, the editor, and one runtime per game project

```text
application
    -> renderer backend (self-registering)
    -> wrapper / feature AddOns
    -> platform layer
    -> engine core
```

---

## What you need

### Required

- CMake 3.22 or newer
- a C++20-capable compiler

### Windows setup

- Visual Studio 2022 or newer with *Desktop development with C++*
- Windows SDK
- CMake

This is enough for the Win32 platform layer and the Direct3D 11 backend.

For the **Vulkan** backend you also need the Vulkan SDK (its `dxc.exe` compiles the HLSL
shaders to SPIR-V; exported games ship precompiled shaders and do not need the SDK).

### Fetched automatically

On the first configure CMake downloads Jolt Physics (`KROM_WITH_PHYSICS`) and miniaudio
(`KROM_WITH_AUDIO`) via `FetchContent`.

### Optional

- Ninja, if you prefer it to the Visual Studio generator
- GLFW, for the GLFW platform layer

---

## Main targets

### `engine_core`

The main engine library: ECS, scene systems, asset pipeline, collision queries, renderer
abstraction, render graph, renderer runtime systems, job system, serialization. Every
other target depends on it, and it depends on no AddOn.

### `engine_platform_win32` / `engine_platform_glfw`

Window creation, input and threading integration. The GLFW layer is only built when
GLFW is found (`KROM_USE_GLFW`).

### `engine_dx11`, `engine_vulkan`, `engine_null`

The device backends. They register themselves with `DeviceFactory` at static
initialization time, so they must be linked with `krom_link_self_registering_addon`
(see below). `engine_null` is a no-op device for tests and headless runs.

### Feature and gameplay AddOns

`engine_forward`, `engine_mesh_renderer`, `engine_lighting`, `engine_shadow`,
`engine_gtao`, `engine_contact_shadow`, `engine_ssr`, `engine_probes`,
`engine_surface_cache`, `engine_outline`, `engine_camera`, `engine_pbr`, …,
`engine_script`, `engine_physics`, `engine_audio`, `engine_animation`,
`engine_particles`, `engine_prefab`, `engine_gameplay`. See the
[AddOn API Reference](../06_advanced/addon_ref) for the full map.

### `engine_krom_wrapper_win32` / `engine_krom_wrapper_glfw`

The implementation of `krom.h`. It links the feature and gameplay AddOns, so an
application that uses the wrapper only needs the wrapper, a platform layer and a backend.

---

## The example programs

The examples are single source files under `examples/` and are generated **once per
enabled backend** by helper functions in the root `CMakeLists.txt`
(`krom_add_wrapper_example`, `krom_add_wrapper_example_src`, `krom_add_editor`).

```text
examples/adapter_enum.cpp
examples/minimal_window.cpp
examples/textured_quad.cpp
examples/textured_cube.cpp
examples/ibl_sphere.cpp
examples/load_3d_model.cpp
examples/reflection_probe.cpp
examples/editor_scene_runtime.cpp
```

For each backend `<bk>` (`dx11`, `vulkan`) the build produces:

```text
adapter_enum_<bk>
minimal_window_<bk>
textured_quad_<bk>
textured_cube_<bk>
ibl_sphere_<bk>
load_3d_model_<bk>
reflection_probe_<bk>
editor_scene_runtime_<bk>
krom_editor_<bk>                 # only when KROM_BUILD_EDITOR is ON
krom_runtime_<project>_<bk>      # one per folder in projects/ with a krom-project.json
```

Each example picks its backend from the `KROM_APP_BACKEND_*` define of its target
(`examples/ExampleBackend.hpp`), so `textured_cube_vulkan` really runs on Vulkan.

---

## Basic build flow

```bash
cmake -S . -B build
cmake --build build --config Debug
```

- `-S .` → the current folder is the source directory
- `-B build` → generated build files go into `build`

### Visual Studio vs Ninja

Visual Studio is a multi-configuration generator (Debug and Release in one tree):

```bash
cmake -S . -B build
cmake --build build --config Release
```

Ninja is single-configuration; choose the build type when configuring:

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
```

> Building the whole engine is heavy. On machines with little RAM limit the parallel
> jobs, e.g. `cmake --build build -j2`.

---

## Output directories

- executables go to `build/bin` (with Visual Studio: `build/bin/<Config>`)
- libraries go to `build/lib`

```cmake
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)
```

A shared target `krom_copy_assets_to_bin` copies the engine's `shaders/` and `assets/`
folders next to the executables, so the examples run directly after the build.

Engine and runtimes have no console window by default; the log goes to
`logs/<exe name>.log` next to the executable.

---

## Main CMake options

| Option | Default | Meaning |
|---|---|---|
| `KROM_USE_GLFW` | `ON` | build the GLFW platform layer when GLFW is found |
| `KROM_PREFER_GLFW_PLATFORM` | `OFF` | use GLFW for Vulkan executables even where Win32 is available |
| `KROM_BUILD_DX11` | `ON` on Windows | build the Direct3D 11 backend |
| `KROM_BUILD_VULKAN` | `ON` | build the Vulkan backend |
| `KROM_BUILD_EDITOR` | `ON` | build the ImGui editor (`krom_editor_<backend>`) |
| `KROM_WITH_PHYSICS` | `ON` | build the physics simulation (fetches Jolt); physics components always load |
| `KROM_WITH_AUDIO` | `ON` | build audio playback (fetches miniaudio) |
| `KROM_WITH_PARTICLES` | `ON` | build particle rendering; the simulation is always built |
| `KROM_SHOW_CONSOLE` | `OFF` | show a console window next to the engine window |

Example: DX11 only, no editor:

```bash
cmake -S . -B build -DKROM_BUILD_VULKAN=OFF -DKROM_BUILD_EDITOR=OFF
```

---

## Self-registering addons

Backend AddOns register themselves through static initialization
(`DeviceFactory::Registrar`). A linker may drop object files it considers unused, which
would silently remove the registration. Link backends with the helper from
`cmake/KromProjectTargets.cmake`:

```cmake
krom_link_self_registering_addon(target addon_target)
```

It links the library with `/WHOLEARCHIVE` (MSVC), `-force_load` (Apple) or
`--whole-archive` (GNU).

Feature AddOns do **not** need it: they are registered explicitly in code.

---

## Adding your own application

### Using the `krom.h` wrapper (recommended)

```cmake
add_executable(my_game src/main.cpp)

target_link_libraries(my_game PRIVATE
    engine_krom_wrapper_win32
    engine_platform_win32
)

krom_link_self_registering_addon(my_game engine_dx11)
# and/or: krom_link_self_registering_addon(my_game engine_vulkan)
```

### Direct engine path

Link exactly the AddOns you use:

```cmake
add_executable(my_app src/main.cpp)

target_link_libraries(my_app PRIVATE
    engine_core
    engine_mesh_renderer
    engine_lighting
    engine_camera
    engine_forward
    engine_platform_win32
)

krom_link_self_registering_addon(my_app engine_dx11)
```

### Game projects

You normally do not write CMake for a game at all: create a project in the editor (a
folder under `projects/` with `krom-project.json`). CMake picks it up on the next
configure and creates `krom_runtime_<name>_<backend>`, linking the project's scripts.

---

## Minimal mental model

```text
ibl_sphere_dx11
    -> engine_dx11   (via krom_link_self_registering_addon)
    -> engine_krom_wrapper_win32  (forward + pbr + shadow + lighting + gtao + ssr + physics + audio + ...)
    -> engine_platform_win32
    -> engine_core

ibl_sphere_vulkan
    -> engine_vulkan (via krom_link_self_registering_addon)
    -> engine_krom_wrapper_win32  or  engine_krom_wrapper_glfw
    -> engine_platform_win32      or  engine_platform_glfw
    -> engine_core
```

---

## Recommended workflow

1. configure the project
2. build Debug
3. run one example
4. only then change CMake structure if needed
5. after CMake changes, reconfigure
6. if CMake starts behaving inconsistently, clear the build directory and configure again

---

## Summary

- CMake organizes and generates the build
- the engine is split into modules; `engine_core` is the base and links no AddOn
- DX11 and Vulkan are separate, self-registering backend AddOns
- examples, the editor and project runtimes are generated per backend
- backends must be linked with `krom_link_self_registering_addon`
