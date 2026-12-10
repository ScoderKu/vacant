# 07 — Production Plan & Milestones

**Status:** PROPOSED roadmap based on APPROVED scope and targets.  
**Last updated:** 2026-12-10

## 1. Current stage

Design / Pre-production. The main baseline exists, but detailed Behavioral Loop rules and Puzzle Rules remain open. Full production should not begin until those sections are completed enough to support a representative prototype and Technical Blueprint.

## 2. Recommended sequence

### Phase 0 — Complete remaining design

- Refine Behavioral Loop: triggers, loop cycles, state changes, resolution, edge cases and safe progression.
- Refine Puzzle Rules: clue standards, fail states, puzzle difficulty, retry behavior and hint hooks.
- Resolve the Main Location threshold at exactly 50% (>=50% versus >50%).
- Finish a representative level/event design and save-flow edge cases.

**Exit condition:** No unresolved rule that would force major rework of the prototype's core loop.

### Phase 1 — Technical foundation

- Create Godot 4 project and Git workflow.
- Establish input actions, player controller baseline and interaction prototype.
- Create initial folder structure and code conventions.
- Set up a benchmark scene to compare Compatibility and Mobile renderers.

**Exit condition:** A clean project can run the test scene in exported builds and on target machines.

### Phase 2 — Core gameplay prototype

- Player movement and camera.
- Interaction detection and contextual prompts.
- Controlled object pickup/hold/inspection/place.
- Representative environment state change.
- One puzzle designed under the finalized Puzzle Rules.

**Exit condition:** A player can complete a small end-to-end gameplay sequence without developer intervention.

### Phase 3 — Progression and persistence prototype

- One Main Event, 5–6 test Man only as needed to validate event progression, and 1–2 Ex examples.
- Main Location threshold and Main Loop state.
- Loop Save Barrier.
- One Safe Zone.
- Checkpoint and Safe Zone Manual Save.
- Playtime tracking and completion UI.
- Add Profile/Timeline/Replay architecture after the single-Timeline save path is stable.

**Exit condition:** Save/load, Loop activation and progression safety tests pass.

### Phase 4 — Vertical Slice

Target 10–20 minutes with:
- One room, corridor and side room.
- One complete puzzle.
- 2–4 clues.
- One or two environmental changes.
- Audio atmosphere.
- One Safe Zone/checkpoint.
- Representative event progression.

**Exit condition:** The intended emotional experience is demonstrable; benchmark target is credible; playtest feedback is actionable.

### Phase 5 — Validation and scope review

- Run playtests with people unfamiliar with the design.
- Check whether they understand interaction and clues without excessive guidance.
- Check whether the loop feels oppressive but fair.
- Benchmark on UHD 620 and Radeon 660M class systems.
- Re-estimate content and production effort.

**Exit condition:** The team-of-one (developer) has evidence to proceed with full content production and an updated schedule/budget.

### Phase 6 — Full content production

- Build Areas 01–05 using reusable systems.
- Author each M/Man/Ex event.
- Produce narrative evidence, art, environment and audio.
- Integrate localization, accessibility, save reliability and performance tests throughout production.

## 3. Prototype boundary

The first playable prototype should remain deliberately small:
- 10–20 minutes.
- One main room, one corridor, one side room.
- One primary puzzle (a second only if needed to validate a different core mechanic).
- 2–4 clues.
- One or two environment changes.
- One representative interactable object.
- Basic ambience and interaction audio.
- One Safe Zone/checkpoint.

Do not build all five areas, all narrative documents, the full Profile UI or every save edge case before the vertical slice proves the core experience.

## 4. Solo-development rules

- Implement one independently testable feature at a time.
- Avoid creating a unique system for each event.
- Reuse interaction, placement, trigger, event and save patterns.
- Keep assets modular and intentionally reused.
- Use small Git commits/feature branches.
- Record design changes and technical debt.
- Do not treat AI-generated code as tested until it runs in Godot and is reviewed.

## 5. Scope control checklist

Before adding a feature, ask:
1. Does it improve gameplay, UX, story or accessibility in a meaningful way?
2. Can an existing system already solve the problem?
3. What is the implementation and test cost?
4. What is the CPU/GPU/RAM/storage cost?
5. Does it create more content or save-state edge cases?
6. Can it be postponed until after the vertical slice?

If value is small and cost/risk is high, defer or remove it.
