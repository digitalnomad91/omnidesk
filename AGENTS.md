# AGENTS

## Purpose

This repository hosts a Windows-first proof of concept for a distributed desktop / remote-window system.

Agents working in this repository must behave like senior systems programmers, not generic app builders.

## Priorities

1. Keep the architecture aligned with `/docs/architecture.md`.
2. Respect the MVP in `/docs/mvp.md`.
3. Follow the phased order in `/docs/roadmap.md`.
4. Prefer clarity, reviewability, and correct boundaries over speed.

## Hard constraints

- The core runtime must be Rust-first.
- Windows-specific code belongs in platform adapter crates.
- The UI is a thin shell around the runtime, not the center of the system.
- Remote windows are local surrogate windows that render remote content and proxy input.
- Do not implement the system as a full remote desktop first.
- Do not over-promise native shell behavior that Windows does not directly provide.

## Expected behavior for coding agents

- Read the relevant docs before editing code.
- Keep changes scoped to a milestone.
- If a task is too large, break it into explicit sub-steps.
- Call out technical uncertainty instead of papering over it.
- Prefer stubs and interfaces to speculative full implementations.

## First implementation target

The first coding milestone should produce:
- machine identity
- peer discovery
- topology model
- cursor boundary detection
- input ownership transfer
- emergency local reclaim

It should not attempt remote window streaming yet.
