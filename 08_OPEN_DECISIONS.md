# 08 — Open Decisions, Assumptions & Risks

**Status:** Living document  
**Last updated:** 2026-12-10

This list prevents proposals or assumptions from accidentally being treated as approved decisions.

## 1. High-priority design decisions

### OPEN-01 — Behavioral Loop details

The user is still developing the detailed rules. Known approved constraints:
- Emotion: trapped/hopeless, then strong relief/release when the player finds the correct way out.
- Grounded physical reality; no supernatural or impossible spatial distortion.
- Main Loop changes the environment and increases difficulty.
- Remaining Man/Ex remain completable.
- No softlock; at least one plausible route/action remains for every required event.
- Main Loop activation is persistent and triggers a Save Barrier.
- Hints only after a threshold of completed failed loop-resolution cycles, with staged escalation and gaps.

Still open: exact triggers, states, cycle definition, what repeats, what changes, route behavior, resolution action and edge cases. Do not finalize without user input.

### OPEN-02 — Puzzle Rules

The broad puzzle vocabulary is approved: observation, logic, audio and selected object interaction.

Still open:
- Formal clue standards.
- How many mechanics per puzzle.
- What counts as a failed attempt/cycle.
- How the player can recover from invalid interactions.
- Difficulty curve across five areas.
- Exact hint thresholds and cadence.
- Accessibility equivalents for puzzle-critical audio/visual information.

Do not finalize without user input and playtest validation.

### OPEN-03 — Main Event threshold at exactly 50%

The original discussion used both “at least 50%” and “more than 50%”. Decide whether exactly 50% Man is sufficient (`>= 50%`) or loop activation requires strictly more than 50% (`> 50%`). The Main Location remains fixed; an early visit below the threshold is ordinary exploration.

### OPEN-04 — Behavioral Loop save/load edge cases

The Save Barrier rule is approved. Still specify exactly which environment state is serialized and how loading behaves if a save occurs while an object is held, an event animation is active, or the player is in a transition.

### OPEN-05 — Safe Zone/Manual Save behavior during Loop Active

Safe Zone must remain reachable; Manual Save is permitted only there. Specify whether the Safe Zone presentation changes during the loop, while preserving its functional role and physical plausibility.

## 2. UX / UI implementation details

- Profile selection/creation screen flow.
- Number of Profile slots and deletion confirmation.
- Timeline selection and naming/display.
- Continue behavior when several Timelines exist.
- Manual Save slot naming, maximum slots and overwrite confirmation.
- Exact placement/fade duration of interaction prompts.
- Exact crosshair behavior.
- Final completion UI layout and whether inherited area records are labelled.
- Actual controller layout and glyph handling.
- Launch languages.

## 3. Technical decisions

- Final renderer: Compatibility vs Mobile after benchmark.
- Exact autoload/singleton responsibilities.
- Event data representation (Resources, JSON or another format).
- Save file serialization and migration.
- Exact scene-loading strategy.
- Final graphics preset contents and per-option scalability.
- Exact minimum/recommended PC requirements after exported-build testing.

## 4. Narrative/content decisions

- Detailed event list for each of the five areas.
- Local story for each area and how it contributes to the larger mystery.
- Exact identity/content/timing of narrative evidence.
- Exact Main Location and Safe Zone for each area.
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
| Main Loop creates softlock | Contradicts core design | Test every remaining Man under every Loop Active state |
| Save Barrier data corruption | Can destroy a Timeline | Atomic/verified writes; retain old data until new save is validated |
| Replay bypasses loop | Undermines consequences | Only completed levels are replayable; archives are branch sources, not direct restores |
| Too many bespoke events | Solo-dev scope growth | Reuse patterns; classify Small/Medium/Large |
| Hints arrive too early/late | Harms immersion or causes frustration | Tune per puzzle through playtests |
| Low settings remove clues | Makes puzzles unfair | Preserve gameplay-critical visibility/audio at all presets |
| iGPU thermal throttling | Misleading benchmark results | Test exported build for 10–15 minutes and record power/thermal conditions |
| Plot twist foreshadowed too early | Weakens finale | Review all evidence against protagonist-identity restriction |
| Save state too tightly coupled to scene nodes | Breaks after scene refactors | Stable IDs and data-driven state serialization |

## 7. Decision log procedure

When a decision is finalized:
- Add/update the relevant spec.
- Record date, change and rationale in `CHANGELOG.md`.
- Remove or resolve conflicting open items.
- If technical, add a validation test or acceptance criterion.
