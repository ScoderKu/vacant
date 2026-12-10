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

## 2. Prototype objective

Create a 10–20 minute prototype that proves the core experience rather than a broad feature showcase.

Proposed scope:
- One main room.
- One corridor.
- One side room.
- Basic first-person movement.
- Contextual interaction.
- One controlled hold/inspect/place object.
- One main puzzle (a second only if the first is already stable).
- 2–4 clues.
- One or two authored environmental changes.
- Ambient and interaction audio.
- One Safe Zone.
- One checkpoint and a basic save/load test.
- A representative performance benchmark.

Avoid custom asset production unless a placeholder cannot communicate the intended interaction.

## 3. Vertical Slice

After the prototype proves the core loop, build a polished 10–20 minute Vertical Slice with:
- A complete small narrative beat.
- Representative art direction.
- Final-intent audio approach.
- Main/Man/Ex event structure in miniature.
- One loop-related scenario only after its detailed design is approved.
- Save/load and completion UI.
- iGPU performance validation.

The Vertical Slice should answer whether the game is compelling, understandable, feasible and performant.

## 4. Suggested production phases

1. **Design closure:** Finish the detailed Behavioral Loop and Puzzle Rules; resolve remaining high-impact decisions.
2. **Technical foundation:** Create the Godot project structure, input, player controller and interaction baseline.
3. **Core systems:** Implement controlled object handling, event state, environment state and audio foundations.
4. **Save foundation:** Implement one Profile/Timeline, checkpoint, Safe Zone-only Manual Save and Main Loop Save Barrier tests.
5. **Prototype:** Assemble the small playable environment and test the core experience.
6. **Vertical Slice:** Polish the representative experience and validate the performance targets.
7. **Production planning:** Re-estimate content, time and budget from measured results.
8. **Full production:** Build the five areas using reusable systems and controlled event budgets.

Do not begin full content production before the Vertical Slice is accepted.

## 5. Feature workflow

Every feature should follow:
1. Design the smallest useful behavior.
2. Prototype it.
3. Test gameplay and edge cases.
4. Measure performance/storage impact where relevant.
5. Review against approved design constraints.
6. Approve or revise.
7. Integrate and document.

Use one independently testable feature at a time. Avoid large unverified code changes.

## 6. Event and content budget

Each area targets:
- One Main Event.
- Five to six Mandatory Events.
- One to two Extra Events.
- Exactly one Safe Zone.

Across five areas, this is approximately 35–45 events including Main Events. Not every event should be a bespoke complex puzzle. Classify events Small, Medium or Large and reuse interaction/puzzle patterns.

## 7. Version control and documentation

- Use Git feature branches.
- Keep main stable.
- Use concise, reviewable commits.
- Create pull requests for significant design or code changes.
- Keep repository documentation and player-facing content in English.
- Update related documents and CHANGELOG.md whenever an approved decision changes.

## 8. Scope control

Before adding a feature, ask:
- Does it improve gameplay, UX, accessibility or narrative?
- Can an existing system already provide the behavior?
- What is the solo-development cost?
- What is the CPU/GPU/RAM/storage impact?
- Does it create more QA or save-state complexity than its value justifies?

If the value is low and cost is high, defer or remove it.