# Editor MCP Server and AI Assistant

The editor can run a small [Model Context Protocol](https://modelcontextprotocol.io)
server, so an AI client on the same computer (Claude Code, or any MCP client) can look into
the running editor — open scene, camera, console, frame timings, screenshots — and, if you
allow it, change the scene.

---

## Turning it on

1. Editor: **Editor Settings › External Tools › MCP Server**, tick **Enable MCP Server**.
   The port defaults to `47811`. The setting is stored per user, not in the project.
2. The client connects to `http://127.0.0.1:47811/mcp` (the engine repository's
   `.mcp.json` already points there for Claude Code).

The server only listens on `127.0.0.1`. When two editors run with the server on, only the
first one gets the port.

---

## What the tools may do

| Level | Tools may … |
|---|---|
| read | look at the project, scene, entities, camera, console, timings, screenshots |
| view | change only what the editor shows: editor camera, debug view, live render options |
| scene | change the open scene — **only with "Allow Scene Changes"** on; each change is one undo step |

No tool saves scenes or writes project files.

## Tools

| Tool | Result |
|---|---|
| `editor_status` | project, scene, backend, play state, view sizes, the project's scenes, unsaved changes |
| `project_open`, `scene_open` | open a project / a scene (only without unsaved changes) |
| `scene_tree`, `entity_get`, `selection_get` | entities, their components, the selection |
| `camera_get`, `camera_set` | editor camera |
| `screenshot` | PNG of the scene or game view |
| `log_tail` | latest console lines |
| `frame_stats` | CPU/GPU frame time split into stages and passes, render counters |
| `debug_view` | debug views (shadow cascades, normals, GTAO, …) |
| `render_settings_get`, `render_settings_set` | live render options; `reset` restores the project's values |
| `asset_list` | models, prefabs, materials, scripts, scenes, textures, audio |
| `entity_create`, `entity_set`, `entity_delete`, `select` | edit entities like in the hierarchy/inspector |
| `component_add`, `component_remove`, `material_assign` | like the inspector's menus and material drops |
| `script_api` | the C++ script API headers |
| `script_create`, `script_attach`, `script_build` | create, attach and build scripts (never starts *Play*) |

Entity ids are the editor's stable ids: they stay the same while the editor runs
(also across undo/redo), not across restarts.

---

## AI Assistant window

**View › AI Assistant** opens a chat inside the editor that uses exactly these tools.

- **Claude Code** backend: the editor starts `claude` in the project folder in a restricted
  mode — file tools only inside the project, no shell, only the `krom-editor` MCP server.
  If Claude Code is not signed in, the window offers **Log In to Claude**.
- **OpenAI-compatible** backend (**Editor Settings › External Tools › AI Assistant ›
  Backend**): OpenAI, Ollama (`http://localhost:11434/v1`), LM Studio
  (`http://localhost:1234/v1`), llama.cpp and others with tool calls. Its file tools may
  read the project folder and write only below `Assets`.

Each answer of the assistant can be undone as one step.
