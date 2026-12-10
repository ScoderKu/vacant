# Initial Sprint Plan — Prototype

**Status:** PLANNED; task order and estimates may change after each review.  
**Last updated:** 2026-12-10

## 1. Planning assumptions

- Available development time: approximately 15–20 hours per week.
- Prototype target: 10–20 minutes of gameplay.
- Prototype effort envelope: approximately 30–80 hours.
- Backlog estimate: approximately 46–72 focused hours.
- Target execution: roughly 3–4 weeks at the upper part of the weekly availability range, with scope cuts or a short buffer if actual work runs longer.
- Work one independently testable feature at a time.
- Do not treat the sequence as a requirement to finish every optional item if the prototype already proves the intended experience.

## 2. Sprint 0 — Project foundation

**Tasks:** PRO-001–PRO-005  
**Estimate:** 6–9 hours

Goals:
- Confirm local tools and repository.
- Create the Godot project.
- Establish Git hygiene and a minimal folder structure.
- Configure project settings and InputMap.

Exit checks:
- Project opens without errors.
- Test scene runs.
- Input actions are centrally named.
- Repository contains no accidental generated/imported cache files.

## 3. Sprint 1 — Player foundation

**Tasks:** PRO-006–PRO-010  
**Estimate:** 7–12 hours

Goals:
- Build first-person movement and camera.
- Add walk/run.
- Validate collision and comfort.
- Add a minimal pause foundation.

Exit checks:
- Player navigates a test space.
- Mouse look and movement feel stable.
- Pause/resume works without simulation continuing in the background.
- Provisional tuning values are recorded for later review.

## 4. Sprint 2 — Interaction systems

**Tasks:** PRO-011–PRO-016  
**Estimate:** 11–17 hours

Goals:
- Centralized target detection.
- Contextual action prompt.
- Pick-up and controlled hold.
- RMB inspection/rotation.
- Validated placement/release.

Exit checks:
- At least one object completes the full hybrid interaction flow.
- Non-manipulable props remain non-manipulable.
- No arbitrary throwing or unrecoverable object loss.
- Interaction prompts do not remain visible for invalid targets.

## 5. Sprint 3 — Prototype gameplay

**Tasks:** PRO-017–PRO-022  
**Estimate:** 10–16 hours

Goals:
- Greybox one main room, corridor and side room.
- Add representative props and evidence.
- Build one small puzzle with 2–4 clues.
- Demonstrate one or two standalone environmental changes.
- Track only the minimal state required by this prototype.

Exit checks:
- A player can explore, understand the evidence and complete the puzzle.
- The environmental change remains physically plausible.
- No final Behavioral Loop rules or full event architecture are implied.

## 6. Sprint 4 — Audio, persistence and validation

**Tasks:** PRO-023–PRO-030  
**Estimate:** 12–18 hours

Goals:
- Add ambient and interaction audio.
- Establish one Safe Zone concept.
- Add basic checkpoint and save/load.
- Playtest, fix blockers, benchmark and prepare a build.

Exit checks:
- Prototype acceptance criteria AC-PROT-01 through AC-PROT-10 have been reviewed.
- Known issues and performance limitations are recorded.
- The developer explicitly accepts, revises or re-scopes the prototype.

## 7. Daily/working-session rule

At the start of a working session, choose one task or one small subtask. At the end, record:

- What changed.
- What test was run and its result.
- What remains incomplete.
- Whether the estimate or dependency changed.
- The next smallest actionable step.

Do not start a second major system merely because the first one has a small unresolved bug. Fix or isolate the blocker first.

## 8. Scope cut order

When time approaches the upper prototype estimate, cut in this order:

1. Optional polish and decorative props.
2. Extra interaction variations.
3. Additional environmental changes beyond the first convincing one.
4. Nonessential menu/settings refinements.
5. Any second puzzle.

Do not cut:
- A stable controller.
- The core contextual interaction.
- One complete controlled object interaction.
- A fair and finishable small puzzle.
- The first-time playtest.
- An exported build and at least a basic performance check.

If the core experience itself is not working, stop adding content and fix the experience.
