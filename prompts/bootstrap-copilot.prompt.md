# Bootstrap prompt for Copilot / Codex

Use this prompt as the first repo-level implementation request.

```text
You are working inside a repository for a Windows-first proof of concept of a distributed desktop / remote-window application.

Before writing code, read these files and follow them:
- README.md
- docs/architecture.md
- docs/protocol.md
- docs/mvp.md
- docs/roadmap.md
- .github/copilot-instructions.md
- AGENTS.md

Important:
- Do not try to build the entire application in one pass.
- Respect the MVP and milestone order in the docs.
- Treat “remote windows” as local surrogate windows rendering remote content, not literal foreign OS windows injected into the local shell.
- Keep platform-neutral logic separate from Windows-specific interop.
- Use Rust as the primary implementation language and `windows-rs` for Windows API bindings.

Task:
Bootstrap the repository for **Milestone 1 only**.

Milestone 1 scope:
1. Create a Rust workspace layout that matches the architecture docs.
2. Add initial crates/modules for:
   - core
   - protocol
   - discovery
   - platform
   - platform-windows
   - agent
   - desktop app shell
3. Implement skeleton domain models for:
   - machine identity
   - display descriptors
   - workspace topology
   - cursor ownership state
4. Implement protocol message types for:
   - peer advertisement
   - pairing request/response
   - display inventory
   - topology update
   - input ownership request/grant/reclaim
5. Implement a minimal discovery prototype suitable for local testing.
6. Implement Windows display enumeration behind a trait boundary.
7. Implement cursor-boundary detection logic in a platform-neutral module.
8. Stub input ownership transfer interfaces without attempting full remote injection yet.
9. Add logging and diagnostics scaffolding.
10. Add tests for topology adjacency and cursor crossing logic.

Output requirements:
- Show the proposed repo tree first.
- Then create the minimal workspace and code needed for Milestone 1.
- Keep code compile-oriented and minimal.
- Add TODO comments where later Windows interop or networking work will be required.
- Do not implement remote window streaming, surrogate windows, or full input injection in this milestone.
- Do not add speculative features outside the MVP.

Definition of done:
- The repo has a coherent Rust workspace structure.
- Core models compile.
- Discovery and topology modules are scaffolded.
- Cursor crossing logic is testable.
- The code clearly sets up Milestone 2 work without pretending it is already complete.
```
