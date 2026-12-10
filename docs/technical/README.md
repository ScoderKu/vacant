# Technical Documentation

**Status:** Architecture and implementation standards are partly PROPOSED.  
**Last updated:** 2026-12-10

This section defines technical working guidance for the Godot 4 implementation. It must not turn unresolved design choices into fixed architecture.

## Reading order

1. [System Architecture](01_SYSTEM_ARCHITECTURE.md) — proposed system boundaries and data ownership.
2. [Code Conventions](02_CODE_CONVENTIONS.md) — proposed GDScript and repository coding style.
3. [Test Plan](03_TEST_PLAN.md) — test levels, prototype checks and hardware validation.

The project-wide technical baseline and performance direction remain in:

- ../05_TECHNICAL_DIRECTION.md
- ../06_PERFORMANCE_AND_COMPATIBILITY.md

## Decision status

- Architecture and code-style recommendations are PROPOSED until validated through early implementation.
- The exact autoload/singleton list, data format, test framework, renderer and scene-loading strategy remain OPEN.
- Prefer the smallest architecture that supports the prototype. Do not build the full save, replay or event framework before it is needed and approved.
