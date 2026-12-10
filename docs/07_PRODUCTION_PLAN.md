# 07 — Production Plan

**Status:** APPROVED PROCESS DIRECTION; schedule and estimates remain provisional.  
**Last updated:** 2026-12-10

## 1. Production philosophy

VACANT is a solo-developed indie project. The primary risks are scope growth, overbuilding systems before validating them, and spending time on content that does not materially improve the player experience.

Prioritize:
1. Core gameplay.
2. Atmosphere and narrative.
3. Performance and accessibility.
4. Content and visual quality.
5. Optional features.

Work one independently testable feature at a time. Avoid large unverified code changes.

## 2. Immediate direction: start the prototype now

The developer has explicitly chosen to begin implementation before all full-game design questions are resolved. Do not treat complete design closure as a prerequisite for creating the Godot project or building the prototype.

Design work continues in parallel with prototype implementation. The developer retains ownership of unresolved Behavioral Loop and Puzzle Rules decisions. The prototype may validate small, isolated behaviors without pretending those temporary rules are final.

## 3. Prototype objective

Create a 10–20 minute prototype that proves the core experience rather than a broad feature showcase.

Proposed scope:
- One main room.
- One corridor.
- One side room.
- Basic first-person movement.
- Contextual interaction.
- One controlled hold/inspect/place object.
- One main puzzle; a second only if the first is already stable.
- 2–4 clues.
- One or two authored environmental changes.
- Ambient and interaction audio.
- One Safe Zone concept.
- One basic checkpoint and save/load test.
- A representative performance benchmark.

Avoid custom asset production unless a placeholder cannot communicate the intended interaction.

### Prototype exclusions

The first prototype does not implement:
- The complete Behavioral Loop or its final trigger/cycle/resolution rules.
- Formal Puzzle Rules or the full hint cadence.
- All five areas or all local stories.
- The complete Main / Mandatory / Extra event structure across the campaign.
- Multiple Player Profiles, Campaign Timelines or Replay branches.
- Main Loop Save Barrier, Loop Epoch invalidation or immutable replay archives.
- Full release settings, localization and controller support.

The prototype save/load path is deliberately limited. It should avoid fragile state ownership where practical, but it is not the final Profile/Timeline save system.

## 4. Prototype workflow and tasks

Use the task sequence and acceptance checks in:
- docs/production/03_PRODUCT_BACKLOG.md
- docs/production/05_SPRINT_PLAN.md
- docs/production/02_ACCEPTANCE_CRITERIA.md

The current planning estimate is approximately 46–72 focused hours, within the broader 30–80 hour prototype capacity estimate. This is a range, not a deadline or guarantee.

## 5. Vertical Slice

After the prototype proves the core experience, build a polished 10–20 minute Vertical Slice with:
- A complete small narrative beat.
- Representative art direction.
- Final-intent audio approach.
- Main/Man/Ex event structure in miniature, after its rules and content are approved.
- One loop-related scenario only after the detailed Behavioral Loop design is approved.
- Save/load and completion UI appropriate to the validated architecture.
- iGPU performance validation.

The Vertical Slice should answer whether the game is compelling, understandable, feasible and performant.

## 6. Suggested production phases

1. **Project foundation:** create the Godot project, establish repository structure and configure initial settings.
2. **Player foundation:** implement movement, camera, collision and pause basics.
3. **Interaction foundation:** implement contextual interaction and controlled object handling.
4. **Prototype gameplay:** build the small environment, clues, one puzzle and isolated environmental changes.
5. **Prototype validation:** add basic audio and persistence, playtest, benchmark and review.
6. **Design closure and Vertical Slice:** finalize the Behavioral Loop, Puzzle Rules and high-impact progression decisions while polishing a representative segment.
7. **Full production planning:** revise time, asset, content and budget estimates from measured results.
8. **Full production:** build five areas using reusable systems and approved event/content budgets.
9. **Release preparation:** complete accessibility, localization, platform, performance and release validation.

Design closure runs alongside Phases 1–5 where possible. It becomes a gate only for implementing the corresponding unresolved system and for entering full production.

## 7. Event and content budget

Each full-game area targets:
- One Main Event.
- Five to six Mandatory Events.
- One to two Extra Events.
- Exactly one Safe Zone.

Across five areas, this is approximately 35–45 events including Main Events. Not every event should be a bespoke complex puzzle. Classify events Small, Medium or Large and reuse interaction/puzzle patterns.

## 8. Feature workflow

Every feature should follow:
1. Design the smallest useful behavior.
2. Prototype it.
3. Test gameplay and edge cases.
4. Measure performance/storage impact where relevant.
5. Review against approved design constraints.
6. Approve or revise.
7. Integrate and document.

## 9. Version control and documentation

- Use Git feature branches.
- Keep main stable.
- Use concise, reviewable commits.
- Create pull requests for significant design or code changes.
- Keep repository documentation and player-facing content in English.
- Update related documents and CHANGELOG.md whenever an approved decision changes.

## 10. Scope control

Before adding a feature, ask:
- Does it improve gameplay, UX, accessibility or narrative?
- Can an existing system already provide the behavior?
- What is the solo-development cost?
- What is the CPU/GPU/RAM/storage impact?
- Does it create more QA or save-state complexity than its value justifies?

If the value is low and cost is high, defer or remove it.
