# 03 — Event & Level Progression System

**Working technical label:** Event-Driven Level Progression System (EDLPS)  
**Status:** APPROVED BASELINE for event categories and progression constraints; Behavioral Loop details remain OPEN.  
**Last updated:** 2026-12-10

## 1. Event categories

Each level contains three event categories:

### Main Event (M)

- One per level.
- The largest event and the resolution that completes the level.
- Occurs at a fixed Main Location.
- M can be resolved only after all Mandatory Events are completed and the final correct action/condition is satisfied.

### Mandatory Events (Man)

- Target: 5–6 per level.
- Required for M.
- May be independent or dependency-linked.
- Some events can be direct consequences of earlier Man.
- Do not reveal all Man to the player at once. Reveal progressively through discovery and conditions.

### Extra Events (Ex)

- Target: 1–2 per level.
- Optional and independent from main story progression.
- Tell smaller side stories and add world depth.
- Never block M or campaign completion.
- Track completion per level and per Timeline.
- Reveal total available count only after level completion, not before/during play.

## 2. Overall content estimate

For five areas:

| Type | Per area | Five-area estimate |
|---|---:|---:|
| Main Event | 1 | 5 |
| Mandatory Events | 5–6 | 25–30 |
| Extra Events | 1–2 | 5–10 |
| Total | 7–9 | 35–45 |

This is a planning target, not a requirement that every event be a unique large puzzle. Each event should be classified Small, Medium or Large. Reuse systems and event patterns to keep scope feasible for one developer.

## 3. Dependency graph

Man are not all linear. Use dependencies:
- Independent Man can be discovered/completed without another Man.
- Dependent Man becomes available after prerequisites.
- Some Man are direct consequences of earlier events.
- If branches are mutually exclusive, represent a valid branch outcome as the required progression condition rather than requiring impossible completion of both mutually exclusive outcomes.

Each event should have a stable ID and data-driven prerequisites.

Suggested event states (internal):

`Locked → Available → Active → Completed`

These states do not need to be displayed as a checklist to the player.

## 4. Main Location and threshold

- Every level has one fixed Main Location.
- If the player visits before meeting the Man threshold, the visit is ordinary exploration. No Main Loop activates; the player may leave and return later.
- Once the required Man threshold has been met, entering the Main Location activates Main Loop.
- The original discussion used both “at least 50%” and “more than 50%”. Exact inclusivity at exactly 50% remains OPEN. See `08_OPEN_DECISIONS.md`.
- Do not expose the numerical threshold to the player as a progress bar or checklist.

## 5. Main Loop activation and resolution constraints

Approved constraints:
- Main Loop activation triggers an immediate autosave/Save Barrier.
- Main Loop active state persists across exit/reload.
- Remaining Man and Ex can still be completed after activation.
- The environment changes and difficulty increases, but every remaining Man must retain at least one physically plausible route/action to completion.
- Never create a permanent softlock.
- M resolves only when all Man are complete and the correct final action is performed.
- The Safe Zone remains reachable through a plausible route after activation.

OPEN: exact loop triggers, cycle structure, world-state changes, route logic, player actions and resolution rules. Do not invent or finalize these details without the user's further design input.

## 6. Extra Event tracking

- Ex does not affect Main Event requirements.
- Each Ex has a stable ID and completion state.
- Per-area result screen reveals `completed / total` only after area completion.
- No Ex total is shown before or during the level.
- Replay Timeline has independent Ex results.

## 7. Hint policy (high-level approved direction)

- No hint immediately after an ordinary mistake.
- Give the player time to explore and retry.
- Trigger hint stages only after a threshold of completed failed loop-resolution cycles, not every incorrect input or wrong turn.
- Use three gradual levels: subtle cue; attention directed to relevant existing evidence; reasoning principle clarified without giving the answer or executing the solution.
- There are gaps between hint levels; hints do not appear after every failed cycle.
- Tune thresholds to the length/difficulty of each loop; exact counts remain OPEN and should be tested.
- Hints should be conveyed subtly through the environment where feasible; they emphasize clues already available rather than adding arbitrary new evidence.

## 8. Progression safety tests

For each level, test at minimum:
- Enter Main Location below threshold: no loop activation.
- Leave and return after threshold: loop activates exactly once.
- Save/load immediately after activation: loop remains active.
- Each remaining Man is completable in Loop Active state.
- Each remaining Ex remains accessible if intended to be available.
- Safe Zone remains reachable.
- Completing all Man enables the final M resolution.
- Ex completion never accidentally becomes an M prerequisite.
- Repeated loop cycles do not repeatedly trigger Save Barrier.

## 9. Event authoring guidance

A complete event specification should state:
- Event ID and category.
- Narrative purpose and gameplay purpose.
- Prerequisites and discovery conditions.
- Interaction and completion conditions.
- World-state changes.
- Save/persistence behavior.
- Loop Active accessibility and alternate route.
- Hint hooks, if any.
- Performance/content reuse notes.

Use `templates/EVENT_SPEC_TEMPLATE.md`.
