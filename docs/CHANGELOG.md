# Documentation Changelog

## 2026-12-10 — Sprint 0 project foundation

- Confirmed the repository-root Godot project is the project entry point.
- Added a minimal bootstrap Main Scene and set it as the startup scene.
- Added the approved baseline InputMap actions for movement, running, interaction, inspection and pause.
- Added minimal initial folders for assets, scenes, scripts, data and tests.
- Expanded Git ignore rules for generated Godot translation binaries while preserving import metadata.
- Added a Sprint 0 execution log that distinguishes repository changes from local Godot Editor validation.
- Kept the Compatibility renderer as an initial candidate; renderer selection remains subject to Compatibility vs Mobile benchmarking.
- Local editor/runtime checks remain pending developer confirmation.

## 2026-12-10 — Production and technical planning v1.3

- Added production management, requirements, prototype acceptance criteria, the 30-task prototype backlog, roadmap, sprint plan and risk register.
- Added proposed system architecture, GDScript code conventions and test plan.
- Reconciled the production sequence with the developer's latest direction: prototype implementation starts now while detailed design continues in parallel.
- Clarified prototype exclusions: no complete Behavioral Loop, formal Puzzle Rules, full five-area event content, Profiles/Timelines/Replay or Main Loop Save Barrier.
- Expanded Open Decisions so unresolved gameplay, prototype tuning, UI, technical, narrative and release choices remain visibly OPEN.
- Added the current no-visible-character narrative direction to the Game Design Document.
- Updated the documentation index and repository README to reflect the prototype kickoff stage.
- Added a reusable task specification template.
- All implementation conventions and estimates remain provisional until tested or explicitly approved.

## 2026-12-10 — Design baseline v1.2

- Converted and standardized all repository documentation and templates in English.
- Updated event progression with the 5–6 Man and 1–2 Ex per area targets, Main Location behavior, post-loop completion constraints and Ex completion UI.
- Expanded Save Architecture to include local Profiles, independent Campaign/Replay Timelines, completed-level-only Replay, Safe Zone-only Manual Save, one auto-overwritten Checkpoint, Main Loop Save Barriers and immutable Area Entry/Completion records.
- Confirmed that each Timeline keeps its own playtime and completion statistics; no Profile-wide aggregation.
- Recorded the rule that a Replay creates a new independent Timeline, inherits earlier completed areas as immutable history, restarts the selected completed area from its entry state, and continues linearly.
- Added the approved English-only repository and player-facing language policy.
- Kept detailed Behavioral Loop rules, formal Puzzle Rules and the exact-50% threshold inclusivity OPEN.
- No game code or Godot project implementation is included in this documentation-only update.

## 2026-12-10 — Initial baseline v1.0

- Initial documentation structure and design baseline created.
