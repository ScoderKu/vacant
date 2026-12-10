# 08 — Open Decisions, Assumptions & Risks

**Status:** Living document  
**Last updated:** 2026-12-10

This document prevents proposals or assumptions from accidentally being treated as approved decisions.

## 1. High-priority design decisions

### OPEN-01 — Behavioral Loop details

The developer is still developing the detailed rules. Approved high-level constraints:
- Intended emotion: trapped/hopeless, followed by strong relief when the player discovers the correct way out.
- Grounded physical reality; no supernatural or impossible spatial distortion.
- Main Loop changes the environment and increases difficulty.
- Remaining Man and Ex remain completable.
- No softlock; at least one plausible route/action remains for every required event.
- Main Loop activation is persistent and triggers a Save Barrier.
- Hints appear only after a threshold of completed failed loop-resolution cycles, with staged escalation and gaps.

Still OPEN: exact triggers, states, cycle definition, what repeats, what changes, route behavior, player actions, resolution and edge cases. Do not finalize without developer input.

### OPEN-02 — Puzzle Rules

The broad puzzle vocabulary is approved: observation, logic, audio and selected object interaction.

Still OPEN:
- Formal clue standards.
- Mechanics per puzzle.
- What counts as a failed attempt/cycle.
- Recovery from invalid interactions.
- Difficulty curve across five areas.
- Exact hint thresholds and cadence.
- Accessibility equivalents for puzzle-critical audio/visual information.

Do not finalize without developer input and playtest validation.

### OPEN-03 — Main Event threshold at exactly 50%

The discussion used both “at least 50%” and “more than 50%”. Decide whether exactly 50% Man is sufficient (greater-than-or-equal to 50%) or activation requires strictly more than 50%. The Main Location remains fixed; an early visit below threshold is ordinary exploration.

### OPEN-04 — Behavioral Loop save/load edge cases

The Save Barrier rule is approved. Still specify exactly which environment state is serialized and how loading behaves if a save occurs while an object is held, an event animation is active, or the player is in a transition.

### OPEN-05 — Safe Zone/Manual Save behavior during Loop Active

The Safe Zone must remain reachable and is the only Manual Save location. Specify whether its presentation changes during the loop while preserving its functional role and physical plausibility.

## 2. UX and UI implementation details

- Profile selection/creation screen flow.
- Number of Profile slots and deletion confirmation.
- Timeline selection, labels and hierarchy display.
- Continue behavior when several Timelines exist.
- Manual Save slot naming, maximum slots and overwrite confirmation.
- Exact placement/fade duration of interaction prompts.
- Exact crosshair behavior.
- Final completion UI layout and inherited-record labels.
- Controller layout and glyph handling.
- Launch languages.

## 3. Technical decisions

- Final renderer: Compatibility vs Mobile after benchmark.
- Exact autoload/singleton responsibilities.
- Event data representation (Resources, JSON or another format).
- Save serialization, atomic writes and migration.
- Scene-loading strategy.
- Exact graphics preset contents and per-option scalability.
- Final minimum/recommended PC requirements after exported-build testing.

## 4. Narrative and content decisions

- Detailed event list for each of the five areas.
- Local story for each area and how it contributes to the larger mystery.
- Exact narrative evidence and its order of discovery.
- Main Location and Safe Zone for each area.
- Which Ex events form connected side stories.
- Final sequence implementation, while protecting the protagonist twist.

## 5. Deferred release decisions

- Final platform list and release order beyond desktop-first.
- Launch languages.
- Store/platform choice, price, release window and marketing.
- Controller certification and platform-specific requirements.
- Cloud save/online services (not required for initial release).

## 6. Risks to monitor

| Risk | Why it matters | Mitigation |
|---|---|---|
| Main Loop creates a softlock | Contradicts core design | Test every remaining Man in every Loop Active state |
| Save Barrier data corruption | Can destroy a Timeline | Atomic/verified writes; retain old data until new save is validated |
| Replay bypasses Loop | Undermines consequences | Only completed levels are replayable; archives are branch sources, not direct restores |
| Too many bespoke events | Solo-dev scope growth | Reuse patterns; classify Small/Medium/Large |
| Hints arrive too early/late | Harms immersion or causes frustration | Tune per puzzle through playtests |
| Low settings remove clues | Makes puzzles unfair | Preserve gameplay-critical visibility/audio at all presets |
| iGPU thermal throttling | Misleading benchmark results | Test exported build for 10–15 minutes and record power/thermal conditions |
| Plot twist is foreshadowed too early | Weakens finale | Review evidence against protagonist-identity restrictions |
| Save state is coupled to scene nodes | Breaks after scene refactors | Stable IDs and data-driven state serialization |

## 7. Decision log procedure

When a decision is finalized:
- Update the relevant specification.
- Record date, change and rationale in CHANGELOG.md.
- Remove or resolve conflicting open items.
- If technical, add a validation test or acceptance criterion.