# Roadmap & Milestones

**Status:** PROPOSED sequence based on the current approved production direction.  
**Last updated:** 2026-12-10

The roadmap is milestone-driven, not a fixed calendar. Dates should be added only after the developer has a reliable estimate from actual implementation.

## 1. Phase overview

| Phase | Name | Main outcome | Exit gate |
|---|---|---|---|
| 0 | Project Foundation | Godot project opens, repository is clean and basic settings/input are established. | Foundation tasks pass their checks. |
| 1 | Player Foundation | Comfortable first-person movement, camera and pause baseline. | Player can navigate a test space without blocking defects. |
| 2 | Interaction Foundation | Contextual interaction and controlled object handling. | Pick-up, hold, inspect and placement work reliably. |
| 3 | Prototype Gameplay | Small environment, clues, one puzzle and authored environment changes. | A complete short experience can be played. |
| 4 | Prototype Validation | Audio, Safe Zone, basic persistence, playtest and performance evidence. | Prototype acceptance review is complete. |
| 5 | Vertical Slice | Polished representative 10–20 minute segment with a complete local narrative beat. | Developer accepts quality, feasibility and performance. |
| 6 | Full Production | Five areas built with approved reusable systems and content budgets. | All areas and campaign systems meet their acceptance checks. |
| 7 | Release Preparation | Stability, accessibility, localization, platform and store readiness. | Release criteria are met and a release candidate is accepted. |

## 2. Current commitment: Phases 0–4 only

The immediate work is the first prototype. Do not begin full five-area content production now.

Phases 0–4 correspond to the 30 tasks in 03_PRODUCT_BACKLOG.md. The initial planning estimate is 46–72 focused hours, subject to change as Godot implementation reveals actual effort.

## 3. Design work runs alongside the prototype

The developer has explicitly chosen to begin implementation before all design discussions are complete. Design closure is therefore a parallel workstream, not a gate that blocks the technical foundation.

Parallel design work:

- Continue defining the Behavioral Loop with the developer.
- Continue defining formal Puzzle Rules with the developer.
- Resolve the exact Main Event activation threshold at 50%.
- Refine the Safe Zone and save/load edge cases.
- Define prototype puzzle content and clues before their implementation task begins.

No implementation task may invent the final answer to an OPEN design question. The prototype may use isolated experiments with clearly labeled temporary rules.

## 4. Vertical Slice gate

Do not move from prototype to Vertical Slice automatically. First review:

- Does the core experience feel distinctive and understandable?
- Are the controls and object interaction comfortable?
- Can a new player solve the prototype puzzle without guessing?
- Does the environmental change create curiosity rather than arbitrary confusion?
- Does the audio direction work at normal listening levels?
- Is the art direction achievable with the available budget and time?
- Do the exported build and representative iGPU tests support the direction?
- Which systems need redesign before they are reused across five areas?

Re-estimate scope, time and budget using measured results.

## 5. Full-production gate

Before producing all five areas, the following must be approved or sufficiently specified:

- Behavioral Loop rules and progression safety.
- Formal Puzzle Rules and hint behavior.
- Main Event threshold inclusivity.
- Event authoring standards and reusable event patterns.
- Final save/Profile/Timeline architecture and Save Barrier implementation plan.
- Renderer and provisional hardware targets validated with exported builds.
- Vertical Slice quality and production effort accepted by the developer.

## 6. Roadmap change control

A milestone can be split, reordered or re-scoped when implementation evidence justifies it. Record significant changes in CHANGELOG.md and update the backlog and risk register. Do not preserve an unrealistic schedule merely because it was written earlier.
