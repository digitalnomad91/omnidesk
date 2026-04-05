# MVP Technical Spec

## Scope

This MVP is intentionally narrow.

### In scope
- Windows to Windows only
- one repo, one executable, one runtime that can act as UI + agent
- peer discovery on LAN
- manual connect by host and port
- trusted pairing
- display enumeration
- shared virtual display topology
- cursor edge crossing between machines
- keyboard/mouse ownership transfer
- one exported remote window at a time
- one local surrogate window for that remote window
- remote indicator and source-machine label
- input forwarding from surrogate to source
- emergency hotkey to reclaim local control

### Out of scope
- macOS support
- Android support
- Linux support
- multiple simultaneous exported windows
- internet relay or NAT traversal
- deep shell extensions
- installer polishing
- full codec optimization

## Functional requirements

### FR-1: Single binary
The application must run as one Windows executable that supports:
- background agent startup
- user-facing configuration UI
- tray or status presence

### FR-2: Discovery
Machines on the same LAN should discover each other automatically.
Manual add by `host:port` must exist.

### FR-3: Pairing
A user must approve trust before another machine can control input or export windows.

### FR-4: Display topology
The user must be able to place displays from multiple machines onto a shared grid.

### FR-5: Seamless cursor crossing
When the cursor exits a display edge that touches a remote display in the topology, input ownership should transfer to that remote machine.

### FR-6: Input forwarding
Keyboard and mouse events should route to whichever machine currently owns input.

### FR-7: Export remote window
A user can select a top-level window on machine A and host it inside a surrogate top-level window on machine B.

### FR-8: Surrogate interaction
The surrogate window on machine B should:
- show the remote content
- receive focus like a normal window
- forward pointer and keyboard events back to machine A

### FR-9: Remote indicator
The surrogate must clearly indicate:
- this is a remote-hosted window
- which machine actually runs it

### FR-10: Emergency reclaim
A global hotkey must immediately return keyboard and mouse ownership to the local machine.

## Non-functional requirements

### NFR-1: Responsiveness
Cursor crossing and input ownership transfer must feel immediate under normal LAN conditions.

### NFR-2: Stability
If a remote session fails, local control must remain recoverable without rebooting or killing Explorer.

### NFR-3: Observability
The app should expose:
- peer connection state
- current input owner
- active exported window
- session latency
- last error

### NFR-4: Safety
No silent remote control.
Users must see pair requests, active ownership state, and exported-window indicators.

## Recommended MVP milestone breakdown

### Milestone 1: Discovery + topology + input handoff
Deliver:
- machine identity
- peer discovery
- trusted pairing
- display inventory
- topology editor model
- cursor crossing
- ownership transfer
- emergency hotkey

### Milestone 2: Window catalog + surrogate shell
Deliver:
- top-level window enumeration
- window metadata sync
- surrogate local host window
- remote badge and source-machine chrome

### Milestone 3: Single-window export
Deliver:
- source capture for one window
- streamed frame presentation in surrogate
- input forwarding into exported window
- basic reconnect handling

### Milestone 4: Hardening
Deliver:
- telemetry
- better diagnostics
- window lifecycle sync
- source-window behavior policy
- edge-case handling

## Source-side behavior policy

For MVP, the source-side original window may be:
- left visible
- minimized
- visually marked as exported

It should **not** promise universal hiding/removal from the source taskbar in v1.

## UI requirements

### Settings view
- list discovered machines
- connect/disconnect
- approve pair requests
- open topology editor

### Topology editor
- drag-and-drop displays
- snap edges
- save workspace layout
- preview crossing directions

### Window export UI
- list exportable windows from paired machines
- export selected window to this machine
- reclaim exported window

### Status UX
- tray icon or compact status surface
- current input owner
- active remote window
- latency badge

## Acceptance criteria for MVP

The MVP is acceptable when:

1. Two Windows machines on the same LAN can discover and pair.
2. Their displays can be arranged in one virtual topology.
3. The cursor can cross from one machine to the other.
4. Keyboard and mouse follow ownership correctly.
5. One top-level window from machine A can be shown in a surrogate window on machine B.
6. Mouse and keyboard interaction inside that surrogate manipulates the real source window.
7. A user can always recover local control with a hotkey.

## Explicit v1 technical debt

Allowed for v1:
- simple codec or even unoptimized frame transport
- coarse-grained topology update messages
- limited DPI handling
- basic tray UX
- limited source-window behavior options

Not allowed for v1:
- hiding architectural debt behind giant all-in-one classes
- mixing Windows interop directly into core domain types
- building UI logic into the protocol layer
