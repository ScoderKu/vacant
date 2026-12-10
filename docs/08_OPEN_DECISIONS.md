# 08 — Open Decisions, Assumptions & Risks

**Status:** Living document  
**Last updated:** 2026-12-10

This document prevents proposals, estimates and temporary prototype behavior from accidentally becoming approved requirements. An item remains OPEN until the developer explicitly decides it or accepts a validated change.

## 1. High-priority gameplay design decisions

### OPEN-01 — Behavioral Loop details

The developer is still developing the detailed rules. Approved high-level constraints:
- Intended emotion: trapped/hopeless, followed by strong relief when the player discovers the correct way out.
- Grounded physical reality; no supernatural or impossible spatial distortion.
- Main Loop changes the environment and increases difficulty.
- Remaining Man and Ex remain completable.
- No softlock; at least one plausible route/action remains for every required event.
- Main Loop activation is persistent and triggers a Save Barrier.
- Hints appear only after a threshold of completed failed loop-resolution cycles, with staged escalation and gaps.

Still OPEN: exact triggers, states, cycle definition, what repeats, what changes, route behavior, player actions, resolution, event timing and edge cases. Do not finalize without developer input.

### OPEN-02 — Puzzle Rules

The broad puzzle vocabulary is approved: observation, logic, audio and selected object interaction.

Still OPEN:
- Formal clue standards.
- Mechanics and allowed interaction patterns per puzzle.
- What counts as a failed attempt/cycle.
- Recovery from invalid interactions.
- Difficulty curve across five areas.
- Exact hint thresholds and cadence.
- Accessibility equivalents for puzzle-critical audio/visual information.
- Rules for avoiding pixel hunting, arbitrary guessing and unfair ambiguity in all puzzle types.

Do not finalize the formal framework without developer input and playtest validation.

### OPEN-03 — Main Event threshold at exactly 50%

The discussion used both “at least 50%” and “more than 50%”. Decide whether exactly 50% Mandatory completion is sufficient (greater-than-or-equal to 50%) or activation requires strictly more than 50%. The Main Location remains fixed; an early visit below threshold is ordinary exploration.

### OPEN-04 — Behavioral Loop save/load edge cases

The Save Barrier rule is approved. Still specify exactly which environment state is serialized and how loading behaves if a save occurs while an object is held, an event animation is active, the player is in a transition or an interaction is partially complete.

### OPEN-05 — Safe Zone behavior during Loop Active

The Safe Zone must remain reachable and is the only Manual Save location. Specify whether its presentation, lighting, sound or access changes during the loop while preserving its functional role and physical plausibility.

## 2. Prototype design and tuning decisions

These items may be tested in the prototype, but their final values are not already approved:

- Exact walk/run speeds, acceleration/deceleration, collision dimensions and mouse sensitivity.
- Default FOV and camera-bob strength/tuning.
- Whether the small crosshair/dot is needed and its exact behavior.
- Context prompt position, wording, fade timing and input glyph presentation.
- Exact hold distance, object rotation limits, placement validation and collision response.
- Prototype room dimensions, route layout, puzzle content and the 2–4 clue set.
- Which one or two environmental changes are most representative.
- Exact Safe Zone visual/audio treatment in the prototype.
- The amount of onboarding or instruction required for the first-time player.

Initial values in Gameplay & UX are tuning proposals, not validated final values.

## 3. UX and UI implementation details

- Profile selection/creation screen flow.
- Number of Profile slots and deletion confirmation behavior.
- Timeline selection, labels and hierarchy display.
- Continue behavior when several Timelines exist.
- Manual Save slot naming, maximum slots and overwrite confirmation.
- Exact interaction prompt and crosshair presentation.
- Final completion UI layout and inherited-record labels.
- Controller layout, glyph handling and platform-specific behavior.
- Exact graphics preset contents and whether any advanced options are needed.
- Launch languages and localization workflow details.

These decisions must preserve the approved player-facing rules.

## 4. Technical decisions

- Final renderer: Compatibility vs Mobile after benchmark.
- Exact autoload/singleton responsibilities.
- Event and puzzle data representation (Resources, JSON or another format).
- Save serialization, atomic writes, versioning and migration details.
- Scene-loading strategy.
- Final minimum/recommended PC requirements after exported-build testing.
- Automated test framework, if any.
- Asset versioning/Git LFS policy after real binary asset requirements are known.
- Exact folder structure refinements after the project contains real code and assets.
- Save/load behavior for interrupted interactions and transitions.

Do not lock these choices based solely on preference or assumption; use a small comparison or test where practical.

## 5. Narrative and content decisions

- Detailed local story for each of the five areas and how it contributes to the larger mystery.
- Detailed event list for each area.
- Main Location and Safe Zone for each area.
- Event dependencies, discovery order and world-state changes.
- Exact narrative evidence and its order of discovery.
- Which Ex events form connected side stories.
- Specific newspaper, photograph, recording and document content.
- Final sequence implementation, while protecting the protagonist twist.

The current direction avoids visible characters. Any proposal to add a visible character or human encounter requires a deliberate review against the approved loneliness, ambiguity and production direction.

## 6. Deferred release decisions

- Final desktop OS/platform list and release order beyond desktop-first.
- Mobile port scope and schedule.
- Launch languages.
- Store/platform choice, price, release window and marketing.
- Controller certification and platform-specific requirements.
- Cloud save/online services (not required for initial release).
- Final installation size, minimum requirements and graphics presets after validation.

## 7. Risks to monitor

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
| Prototype grows into full production | Delays first playable result | Enforce task scope and prototype exclusions |

## 8. Decision log procedure

When a decision is finalized:
1. Update the relevant specification.
2. Record date, change and rationale in CHANGELOG.md.
3. Resolve or update conflicting open items.
4. Add a validation test or acceptance criterion when the decision is technical or measurable.
5. Update the backlog and roadmap if scope or dependencies change.

Never remove an OPEN item merely because a temporary implementation exists.
