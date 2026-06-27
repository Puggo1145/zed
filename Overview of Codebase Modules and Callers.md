## Architecture Overview

```mermaid
flowchart TB
    subgraph L1["Layer 1 — Primitives"]
        direction LR
        rope ~~~ sum_tree ~~~ collections ~~~ clock ~~~ util ~~~ paths ~~~ scheduler ~~~ zlog
    end

    subgraph L2["Layer 2 — GPUI Framework"]
        direction LR
        gpui ~~~ gpui_macros ~~~ gpui_platform ~~~ gpui_tokio ~~~ gpui_shared_string
    end

    subgraph L3["Layer 3 — Core Infrastructure"]
        direction LR
        text ~~~ fs ~~~ http_client ~~~ db ~~~ settings ~~~ theme ~~~ ui ~~~ proto ~~~ rpc ~~~ release_channel
    end

    subgraph L4["Layer 4 — Network / Auth"]
        direction LR
        client ~~~ livekit_client ~~~ telemetry ~~~ cloud_llm_client ~~~ credentials_provider
    end

    subgraph L5["Layer 5 — Language Intelligence"]
        direction LR
        lsp ~~~ language_core ~~~ language ~~~ languages ~~~ grammars ~~~ multi_buffer ~~~ buffer_diff
    end

    subgraph L6["Layer 6 — Project Model"]
        direction LR
        worktree ~~~ git ~~~ project ~~~ dap ~~~ task ~~~ remote
    end

    subgraph L7["Layer 7 — Extension System"]
        direction LR
        extension ~~~ extension_host ~~~ extension_api ~~~ node_runtime ~~~ language_extension
    end

    subgraph L8["Layer 8 — Editor Core"]
        direction LR
        editor ~~~ vim ~~~ edit_prediction
    end

    subgraph L9["Layer 9 — Workspace Shell"]
        direction LR
        workspace ~~~ collab_ui ~~~ call_ui["call"]
    end

    subgraph L10["Layer 10 — Feature Panels"]
        direction LR
        project_panel ~~~ outline_panel ~~~ terminal_view ~~~ search ~~~ diagnostics ~~~ git_ui ~~~ debugger_ui ~~~ agent_ui ~~~ repl ~~~ markdown_preview ~~~ command_palette ~~~ picker ~~~ notifications
    end

    subgraph L11["Layer 11 — App Binaries"]
        direction LR
        zed_app["zed"] ~~~ collab_server["collab"]
    end

    L1 --> L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L5 --> L6
    L6 --> L7
    L7 --> L8
    L8 --> L9
    L9 --> L10
    L10 --> L11

    L1 --> L3
    L3 --> L5
    L4 --> L6
    L6 --> L9
    L3 --> collab_server
```

---

## Layer-by-Layer Crate Reference

### Layer 1 — Primitives
| Crate | Role |
|---|---|
| `rope` | Efficient gap-buffer/rope for text storage |
| `sum_tree` | B-tree backbone used in buffers, worktrees, display maps |
| `collections` | Custom `HashMap`, `IndexMap`, and other helpers |
| `clock` | Lamport/vector clocks for CRDT conflict resolution |
| `util` | Miscellaneous utilities |
| `paths` | Platform-aware canonical paths (`~/.config/zed`, etc.) |
| `scheduler` | GPUI's cooperative async task scheduler |
| `zlog` / `ztracing` | Structured logging and tracing |

### Layer 2 — GPUI UI Framework
| Crate | Role |
|---|---|
| `gpui` | GPU-accelerated immediate-mode UI; entities, concurrency, flexbox layout |
| `gpui_macros` | Proc-macros (`#[derive(IntoElement)]`, `actions!`, etc.) |
| `gpui_platform` | Platform display/input abstraction (macOS Metal, Linux Wayland/X11, Windows) |
| `gpui_tokio` | Tokio bridge for GPUI's async runtime |

### Layer 3 — Core Infrastructure
| Crate | Role |
|---|---|
| `text` | CRDT-based text buffer (`Buffer`, `Anchor`, `Point`) built on rope + sum_tree |
| `fs` | Filesystem abstraction and file watching |
| `http_client` / `reqwest_client` | HTTP client abstraction |
| `db` / `sqlez` | SQLite-backed local database for workspace persistence |
| `settings` | Typed, layered settings system with JSON schema |
| `theme` / `syntax_theme` | Theme data model and syntax highlighting |
| `ui` | Shared design-system components (buttons, inputs, lists) |
| `proto` | Protobuf message definitions for client↔server RPC |
| `rpc` | WebSocket RPC machinery (framing, multiplexing, encryption) |

### Layer 4 — Network / Auth
| Crate | Role |
|---|---|
| `client` | Authenticates with zed.dev, manages WebSocket, user/org model |
| `livekit_api` / `livekit_client` | LiveKit audio/video for collaborative calls |
| `telemetry` | Anonymous usage metrics |
| `cloud_llm_client` | REST client for Zed Cloud LLM APIs |
| `credentials_provider` | OS keychain/credential storage |

### Layer 5 — Language Intelligence
| Crate | Role |
|---|---|
| `lsp` | Spawns and drives LSP server processes; pure protocol |
| `language_core` | Core types: `LanguageConfig`, `Grammar`, `HighlightMap` |
| `language` | Language registry: matches files to grammars/LSPs |
| `languages` | ~90 built-in language definitions + tree-sitter bindings |
| `grammars` | Compiled tree-sitter WASM grammars |
| `multi_buffer` | Virtual buffer splicing multiple real buffers (search results, diffs) |
| `buffer_diff` | Diff computation between buffer snapshots |

### Layer 6 — Project Model
| Crate | Role |
|---|---|
| `worktree` | Background filesystem scanner; canonical view of a directory |
| `git` | Git status/blame/diff via libgit2 |
| `project` | **Central hub**: owns worktrees, buffers, LSP stores, DAP, tasks, terminal |
| `dap` | Debug Adapter Protocol client |
| `task` | Task definitions and templates |
| `remote` / `remote_server` | SSH-based remote editing |

### Layer 7 — Extension System
| Crate | Role |
|---|---|
| `extension_host` | Wasmtime runtime that sandboxes extension WASM modules |
| `extension_api` | Public crate extension authors build against |
| `node_runtime` | Downloads and runs Node.js for JS-based LSPs/formatters |

### Layer 8 — Editor Core
| Crate | Role |
|---|---|
| `editor` | Full-featured text editor: input, display map, completions, diagnostics, inlays, git gutter, inline AI |
| `vim` | Vim emulation as a keybinding/action overlay on `editor` |
| `edit_prediction` | Inline ghost-text prediction (Zeta/Copilot) |

### Layer 9 — Workspace Shell
| Crate | Role |
|---|---|
| `workspace` | Window chrome: panes, tabs, panels, dock, status bar, modal layer, persistence |
| `collab_ui` | Collaboration UI: channel list, room, following, guest indicators |
| `call` | In-progress audio call state |

### Layer 10 — Feature Panels
| Crate | Role |
|---|---|
| `project_panel` | File tree panel |
| `outline_panel` | Document symbol/structure panel |
| `terminal` / `terminal_view` | Integrated terminal emulator |
| `search` | Project-wide and buffer search |
| `diagnostics` | Aggregated LSP errors panel |
| `git_ui` | Git diff, history, blame UI |
| `debugger_ui` | DAP-based debugger UI |
| `agent` / `agent_ui` | AI coding agent (chat + inline edits) |
| `repl` | Jupyter REPL / notebook support |
| `command_palette` | ⌘K command palette |
| `picker` | Generic fuzzy-search picker (file finder, theme selector, etc.) |

### Layer 11 — App Binaries
| Crate | Role |
|---|---|
| `zed` | Desktop app entry point: `main()`, CLI args, crash handler, single-instance |
| `collab` | Collaboration **server** binary (Axum + Postgres, no GPUI) |

---

## Key Design Observations

1. **GPUI is load-bearing everywhere.** It provides not just rendering but the entire concurrency model (`Entity`, `spawn`, `AsyncApp`). Almost every crate above Layer 1 depends on it.

2. **`project` is the central hub.** It owns and coordinates buffers, worktrees, LSP connections, git, DAP, and tasks. Both `editor` and `workspace` depend on it, but it has no dependency on them — it's the domain model.

3. **`text` + `rope` + `sum_tree` form an isolated CRDT layer.** They have no UI dependency, which is why the `collab` server binary can reuse them for operational transforms without pulling in GPUI.

4. **`collab` (the server) is architecturally isolated.** It's a pure Tokio/Axum binary sharing only `rpc`/`proto`/`text`/`clock` with the client — no editor, no workspace.

5. **`workspace` is the "OS", panels are "apps".** `workspace` manages the window shell; feature panels run inside it as items/docks.

6. **Extensions run in Wasmtime sandboxes** via `extension_host`, bridged into the language/LSP layer through `extension_api`.

---

A good onboarding path through the code: `text` → `language` → `project` → `editor` → `workspace` → `zed`.
