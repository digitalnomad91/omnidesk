# OmniDesk

Windows-first proof of concept for a distributed desktop and remote-window system.

## Vision

OmniDesk aims to make multiple computers feel like one contiguous workspace:

- share keyboard and mouse across machines
- arrange displays from multiple machines on one virtual grid
- move the cursor seamlessly across machine boundaries
- export a window from one machine and host it inside a surrogate top-level window on another machine
- forward input from the surrogate window back to the source machine

The long-term goal is a platform-neutral core with Windows, macOS, Linux, and Android adapters. The MVP is **Windows to Windows only**.

## Important framing

This project does **not** attempt literal cross-machine native window teleportation.

For MVP, a "remote window" means:

- the source app continues running on its original machine
- the destination machine creates a **local surrogate top-level window**
- the surrogate window renders a live stream of the remote window
- mouse and keyboard input inside the surrogate window are forwarded back to the source machine
- taskbar presence on the destination machine belongs to the surrogate window, not the original foreign window

That framing keeps the architecture technically realistic and gives us a path to ship a working PoC.

## Core MVP features

- Single installable executable that can operate in UI mode or background agent mode
- LAN peer discovery plus manual connect by `host:port`
- Persistent trusted pairing between machines
- Display topology editor with drag-and-drop layout
- Shared cursor and keyboard across arranged displays
- Remote window export into a local surrogate window
- Remote input forwarding for hover, click, type, drag, and scroll
- Subtle remote indicator showing source machine and connection status
- Emergency hotkey to reclaim local input immediately

## Non-goals for v1

- True shell replacement
- Deep taskbar / Explorer integration hacks
- Internet NAT traversal
- Cross-platform runtime
- Perfect disappearing source taskbar entries for arbitrary third-party windows
- Full multi-window compositor

## Why Rust

Rust is the recommended core language because it gives us:

- strong performance characteristics for low-latency input, networking, and rendering
- explicit boundaries for unsafe Windows interop
- a path toward platform-neutral core modules with platform-specific adapters
- direct access to Win32 and WinRT through `windows-rs`

## Recommended repository layout

```text
.
├── .github/
│   └── copilot-instructions.md
├── AGENTS.md
├── README.md
├── docs/
│   ├── architecture.md
│   ├── protocol.md
│   ├── mvp.md
│   └── roadmap.md
└── prompts/
    └── bootstrap-copilot.prompt.md
```

## How to use this repo with Copilot / Codex

1. Create the repo with these markdown files first.
2. Commit the documentation before asking Copilot to generate code.
3. Start with documentation-backed scaffolding only.
4. Build in phases:
   - discovery and machine identity
   - display topology
   - input ownership transfer
   - surrogate window shell
   - remote window export
5. Do not ask Copilot to build the full app in one shot.

See `prompts/bootstrap-copilot.prompt.md` for the initial bootstrapping prompt.

## First implementation milestone

The first milestone should **not** stream remote windows yet.

It should prove:

- peer discovery
- display enumeration
- virtual topology editing model
- cursor edge detection
- input ownership transfer between two Windows machines
- emergency return-to-local hotkey

Once that is stable, move to remote surrogate window support.
