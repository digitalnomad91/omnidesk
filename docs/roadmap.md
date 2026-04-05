# Roadmap

## Phase 0: Documentation-first bootstrap
Deliverables:
- repo scaffold
- README
- architecture spec
- protocol spec
- MVP scope document
- Copilot instructions
- initial bootstrap prompt

## Phase 1: Core foundations
Goals:
- workspace and machine identity
- peer discovery
- pairing store
- protocol skeleton
- logging and diagnostics

Exit criteria:
- two machines can discover each other and establish a trusted session

## Phase 2: Display graph and seamless input
Goals:
- display enumeration
- topology editor model
- adjacency calculation
- cursor boundary detection
- input ownership transfer
- emergency reclaim

Exit criteria:
- cursor and keyboard move correctly between two machines on a shared virtual layout

## Phase 3: Window catalog and lifecycle tracking
Goals:
- top-level window enumeration
- lifecycle tracking
- exportable-window model
- source metadata sync

Exit criteria:
- destination machine can browse a live list of source windows

## Phase 4: Surrogate host window
Goals:
- create a native local top-level host window
- local drag/move/resize/minimize behavior
- remote badge and source machine display
- protocol events for surrogate lifecycle

Exit criteria:
- local surrogate window can be created and controlled even before video streaming is connected

## Phase 5: Single-window capture and presentation
Goals:
- capture one top-level source window
- transmit frame metadata and image data
- decode and present inside surrogate
- reconnect/frozen-state overlay

Exit criteria:
- one source window is visible on the destination machine with acceptable responsiveness

## Phase 6: Remote interaction
Goals:
- map surrogate mouse coordinates to source coordinates
- send click, hover, drag, wheel, and keyboard events
- focus synchronization
- close/minimize semantics

Exit criteria:
- users can interact with the exported window naturally

## Phase 7: Hardening and polish
Goals:
- telemetry
- failure recovery
- diagnostics panel
- better DPI handling
- better source-window export policies

Exit criteria:
- the PoC is stable enough for real desk use

## Phase 8: Platform-neutral expansion planning
Goals:
- firm up cross-platform interfaces
- identify macOS adapter shape
- identify Android adapter shape
- separate core assumptions from Windows-only assumptions

Exit criteria:
- architecture is ready for a second platform backend

## Deferred work
Explicitly deferred until after Windows-first success:
- hardware encoding pipeline
- multi-window export
- internet relay/NAT traversal
- shell extensions
- Android and macOS backends
