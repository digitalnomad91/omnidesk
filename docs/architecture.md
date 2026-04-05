# Architecture

## 1. Design goals

The architecture should optimize for:

- low input latency
- predictable ownership of keyboard and mouse
- a clean separation between platform-neutral logic and OS-specific adapters
- the ability to add future platform backends without rewriting the protocol
- incremental delivery through thin vertical slices

## 2. Architectural model

OmniDesk is a **distributed desktop coordination system** with two planes:

- **control plane**: discovery, pairing, topology sync, session state, metadata
- **data plane**: input events, cursor ownership transfer, remote frame transport

The application is a single binary with two runtime modes:

- **desktop mode**: configuration UI, tray controls, local agent
- **agent mode**: background process for discovery, sessions, capture, input routing

## 3. Remote window model

A remote window is represented by two linked entities:

### Source-side exported window
A real top-level application window on the machine where the app is actually running.

Tracked metadata:
- machine id
- process id
- native window id / HWND
- title
- icon
- bounds
- z-order hint
- focus state
- export state

### Destination-side surrogate window
A local top-level window that behaves like a normal local host window and renders the remote content.

Responsibilities:
- host the decoded frame stream
- show remote window chrome/badge
- integrate with local taskbar rules as a local window
- forward input to source
- emit local lifecycle events back to the source

## 4. Major subsystems

### 4.1 Core domain
Pure logic with no OS bindings.

Modules:
- `machine_identity`
- `topology`
- `session`
- `window_catalog`
- `input_router`
- `remote_window`
- `telemetry`

### 4.2 Platform abstraction layer
Traits and interfaces that hide platform-specific API usage.

Interfaces:
- `DisplayProvider`
- `InputCapture`
- `InputInjector`
- `WindowTracker`
- `WindowCapturer`
- `SurrogateWindowHost`

### 4.3 Windows adapter
Implements the platform traits using:

- Win32 window enumeration and event hooks
- Raw Input for keyboard/mouse capture
- SendInput for input injection
- cursor coordinate APIs
- Windows.Graphics.Capture for per-window capture
- Desktop Duplication as a fallback for display capture
- D3D-backed rendering into surrogate windows

### 4.4 Discovery and pairing
Manages LAN discovery, machine identity, trust establishment, and reconnect.

Responsibilities:
- peer advertisement
- peer discovery
- persistent machine identity
- trusted pairing records
- session key negotiation
- manual connect fallback

### 4.5 Transport
Handles message framing and streams.

Channels:
- reliable control channel
- low-latency input channel
- frame transport channel
- telemetry channel

### 4.6 Configuration UI
A thin desktop UI responsible for:
- device and display arrangement
- connection management
- pairing approvals
- diagnostics
- toggling exported windows

This UI should remain separate from the remoting engine.

## 5. Recommended crate / module layout

```text
omnidesk/
├── apps/
│   └── desktop/
├── crates/
│   ├── core/
│   ├── protocol/
│   ├── discovery/
│   ├── transport/
│   ├── platform/
│   ├── platform-windows/
│   ├── agent/
│   ├── surrogate-host/
│   └── telemetry/
└── docs/
```

### Suggested responsibilities

#### `crates/core`
Domain types and business logic:
- machine ids
- display graphs
- cursor ownership state machine
- exported window state machine

#### `crates/protocol`
Shared message schemas:
- discovery payloads
- handshake messages
- topology diffs
- input event packets
- window export messages

#### `crates/discovery`
LAN discovery:
- UDP broadcast or mDNS adapter
- peer registry
- reachability checks

#### `crates/transport`
Connection/session logic:
- message framing
- multiplexed channels
- reconnection
- session encryption hooks

#### `crates/platform`
Traits:
- display enumeration
- window tracking
- input capture/injection
- capture sources
- surrogate host API

#### `crates/platform-windows`
Windows-specific implementations.

#### `crates/agent`
Orchestration layer:
- session manager
- topology coordinator
- export manager
- input ownership manager

#### `crates/surrogate-host`
Local top-level window host for remote surfaces.

#### `apps/desktop`
Settings, diagnostics, tray UX.

## 6. State model

### 6.1 Session states
- discovered
- paired
- connecting
- connected
- degraded
- disconnected

### 6.2 Input ownership states
- local
- handing_off
- remote_owned
- reclaiming
- emergency_local

### 6.3 Window export states
- local_only
- export_requested
- exporting
- remote_visible
- export_suspended
- export_failed
- reclaimed

## 7. Topology model

The topology system is a first-class graph, not ad hoc screen math.

Each display has:
- machine id
- display id
- logical bounds
- scale factor
- orientation
- primary flag

The combined workspace is a single virtual coordinate space.
Cursor crossings are determined by edge adjacency in this space.

## 8. Rendering model

For MVP:

1. source side enumerates exportable windows
2. user exports one window
3. source side captures that window
4. frames are encoded and sent to the destination
5. destination surrogate window decodes and presents the content
6. destination sends mouse/keyboard events back to source

Future refinements:
- dirty-rect aware transport
- hardware encode/decode
- occlusion awareness
- adaptive frame pacing
- multi-window export

## 9. Shell integration model

The project should not attempt to inject foreign windows directly into another machine's shell.

Instead:
- the destination creates a normal local surrogate window
- taskbar grouping and app identity are managed locally
- the surrogate exposes the remote origin through chrome, tooltip, or context menu

This is the safe architectural abstraction for MVP.

## 10. Security model

Requirements:
- explicit trust before accepting control
- visible active-session indicators
- opt-in exported windows
- signed or versioned protocol messages
- future support for certificate-based pairing or pre-shared trust

## 11. Observability

Add first-class diagnostics from the start:
- session RTT
- dropped frames
- input handoff timing
- capture latency
- decode latency
- machine mismatch / stale topology detection

## 12. Technical risks

### High risk
- making input handoff feel seamless under real-world network jitter
- maintaining robust capture for diverse third-party windows
- dealing with elevated apps and UIPI restrictions
- making surrogate windows feel local without overpromising shell parity

### Medium risk
- display scale and DPI mismatches
- multi-monitor coordinate normalization
- source-side window hiding/minimizing edge cases
- reconnect behavior when machines sleep or roam

### Low risk
- peer discovery
- topology persistence
- basic pairing UI
- diagnostics and logging

## 13. Delivery strategy

Build the system in narrow slices:

1. discovery and trusted pairing
2. display graph and cursor crossing
3. input ownership transfer
4. local surrogate shell
5. single-window capture and presentation
6. remote input into exported window
7. stabilization and telemetry
