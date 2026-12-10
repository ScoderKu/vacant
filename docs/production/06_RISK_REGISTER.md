# Production Risk Register

**Status:** Living document  
**Last updated:** 2026-12-10

Likelihood and impact are qualitative planning judgments. Reassess them after the prototype and Vertical Slice.

| ID | Risk | Likelihood / impact | Early warning | Mitigation / response | Status |
|---|---|---|---|---|---|
| RISK-01 | Prototype scope expands into a partial full game. | High / High | More systems or rooms are added before the core flow is playable. | Enforce the 10–20 minute scope, backlog dependencies and scope-cut order. Defer full-game architecture where not needed. | OPEN |
| RISK-02 | Behavioral Loop is implemented before its rules are agreed. | Medium / High | Temporary environmental changes become coupled to a supposed final loop. | Keep prototype changes isolated and explicitly temporary. Do not define cycle logic, route rules or resolution without developer approval. | CONTROLLED |
| RISK-03 | Puzzle design becomes opaque or guess-based. | Medium / High | Testers cannot explain why the solution works. | Use visible evidence, record first-time playtests and refine clue relationships. Formal Puzzle Rules remain a design workstream. | OPEN |
| RISK-04 | Main Loop or event dependencies create a softlock. | Medium / Critical | A remaining Mandatory Event or Safe Zone becomes inaccessible after world changes. | Later test every required event in Loop Active states, model dependencies explicitly and preserve a plausible route. | DEFERRED TO LOOP DESIGN |
| RISK-05 | Main Loop activation threshold remains ambiguous. | Certain / Medium | Code uses 50% or greater-than-50% without an approved rule. | Keep the exact-50% decision OPEN and use a configurable placeholder only in a clearly isolated experiment. | OPEN |
| RISK-06 | Full save system becomes too complex too early. | High / High | Prototype work is blocked by Profiles, Replay or Loop Epoch handling. | Implement only prototype persistence first; develop the final architecture in validated layers after the core experience. | CONTROLLED |
| RISK-07 | Save Barrier data corruption or old-save bypass occurs. | Medium / Critical | Invalid saves are deleted before a new autosave is verified. | For the final system, write/validate/commit in crash-safe order and test recovery. Do not implement the full Barrier in the prototype. | DEFERRED TO SAVE MILESTONE |
| RISK-08 | Renderer or target hardware assumptions are wrong. | Medium / High | Editor performance looks good but exported iGPU builds stutter or fail. | Compare Compatibility and Mobile renderers in the same scene; profile exported builds on representative devices. | OPEN |
| RISK-09 | Performance constraints damage art/readability unnecessarily. | Medium / High | Important clues disappear at Low settings or assets become visually muddy. | Preserve gameplay-critical visibility and sound; optimize based on measurement rather than assumptions. | OPEN |
| RISK-10 | Controlled object handling feels awkward or unstable. | Medium / Medium | Objects jitter, clip, obstruct the camera or become unreachable. | Keep interaction limited to selected props; validate placement and edge cases before expanding object types. | OPEN |
| RISK-11 | Narrative twist is revealed too early. | Medium / High | Early evidence points directly to protagonist's former participation or identity. | Review every clue against the protected-twist rule; focus early evidence on facilities, incidents and the organization. | OPEN |
| RISK-12 | Audio becomes a production bottleneck or hides critical information. | Medium / Medium | Important sounds are difficult to source/mix or puzzles depend on subtle audio alone. | Prototype audio early, use reusable layers and provide accessibility alternatives for critical cues. | OPEN |
| RISK-13 | Asset production consumes too much solo-development time or budget. | High / High | Unique assets are commissioned before the prototype validates the scene. | Use greybox/placeholders first; prioritize modular reusable assets and stage spending within the planning budget. | OPEN |
| RISK-14 | Documentation and implementation drift apart. | Medium / Medium | Code behavior contradicts the approved design docs. | Update affected docs with reviewed behavior; record baseline changes in CHANGELOG.md. | CONTROLLED |
| RISK-15 | Large AI-generated code changes are difficult to verify. | Medium / High | Multiple untested systems are changed in one commit. | Work one feature at a time, request small diffs, inspect code and run targeted tests before merge. | CONTROLLED |
| RISK-16 | Performance test results are misleading. | Medium / Medium | Tests are run only in the editor or without recording settings/power conditions. | Use exported builds; record resolution, settings, driver, hardware, thermal and frame-time observations. | OPEN |
| RISK-17 | Important decisions remain unresolved when full production begins. | Medium / High | Areas are being authored while Loop, puzzle or save rules are still shifting. | Require the Vertical Slice/full-production gate in 04_ROADMAP_AND_MILESTONES.md. | CONTROLLED |

## Review cadence

Review this register:
- At the end of each prototype sprint.
- After any major architecture or design change.
- Before accepting the Vertical Slice.
- Before authorizing full production.

When a risk becomes an issue, add a concrete backlog task and link it to the relevant risk ID.
