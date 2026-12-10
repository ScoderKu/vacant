# Production Documentation

**Status:** Active planning baseline  
**Last updated:** 2026-12-10

This section turns the approved VACANT design baseline into an executable, reviewable production process. It does not replace the game design documents.

## Reading order

1. [Project Management](00_PROJECT_MANAGEMENT.md) — working agreements, task flow and definitions of ready/done.
2. [Requirements](01_REQUIREMENTS.md) — traceable requirements derived from approved decisions.
3. [Acceptance Criteria](02_ACCEPTANCE_CRITERIA.md) — prototype completion checks.
4. [Product Backlog](03_PRODUCT_BACKLOG.md) — task IDs, dependencies, estimates and completion checks.
5. [Roadmap & Milestones](04_ROADMAP_AND_MILESTONES.md) — project phases and exit gates.
6. [Sprint Plan](05_SPRINT_PLAN.md) — the initial prototype work sequence.
7. [Sprint 0 Execution Log](SPRINT_0_EXECUTION_LOG.md) — repository implementation status and outstanding local verification.
8. [Risk Register](06_RISK_REGISTER.md) — scope, design, technical and production risks.
9. [Task Template](../templates/TASK_SPEC_TEMPLATE.md) — reusable task specification.

## Relationship to the design baseline

The approved design source of truth remains in the numbered documents directly under docs/:

- Project vision and scope: 00_PROJECT_CHARTER.md
- Game, story and creative direction: 01_GAME_DESIGN.md
- Player movement, interaction and UX: 02_GAMEPLAY_AND_UX.md
- Events and progression: 03_EVENT_AND_LEVEL_PROGRESSION.md
- Profiles, Timelines and saves: 04_SAVE_PROFILE_TIMELINE.md
- Technical direction: 05_TECHNICAL_DIRECTION.md
- Hardware and performance: 06_PERFORMANCE_AND_COMPATIBILITY.md
- Production process: 07_PRODUCTION_PLAN.md
- Unresolved decisions: 08_OPEN_DECISIONS.md
- Project language: 09_LANGUAGE_POLICY.md

If a production document appears to conflict with an approved design document, the latest explicit developer-approved decision takes precedence. Correct the affected documents and record the change in CHANGELOG.md.

## Current stage

**Prototype kickoff / project setup.** The repository contains the Godot project root and the initial documentation. Sprint 0 repository work is being completed; local editor/runtime validation is tracked separately in the Sprint 0 Execution Log.

The detailed Behavioral Loop and formal Puzzle Rules remain OPEN. Prototype work may validate movement, interaction, clues, a small puzzle, audio and a standalone authored environmental change. It must not silently define the complete Loop or final puzzle framework.

## Status vocabulary

- **APPROVED BASELINE** — explicitly agreed current direction.
- **PROPOSED** — a candidate solution awaiting approval or technical validation.
- **OPEN** — not decided; must not be implemented as though it were a requirement.
- **PLANNED** — accepted as a task to attempt, not yet completed.
- **IN PROGRESS** — currently being implemented.
- **DONE** — task acceptance checks passed.
- **VALIDATED** — tested with repeatable evidence in a representative build or playtest.
- **DEFERRED** — intentionally outside the current milestone.

## Source of truth

- Design baseline: numbered documents directly under docs/.
- Production planning and task status: docs/production/.
- Technical proposals and test guidance: docs/technical/.
- If documents conflict, the latest explicit developer-approved decision takes precedence.
- Detailed Behavioral Loop rules, formal Puzzle Rules and the exact 50% threshold inclusivity remain OPEN.
- All repository and player-facing content is authored in English.
