# Documentation Changelog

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