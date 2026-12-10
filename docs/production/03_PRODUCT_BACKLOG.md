# Product Backlog — Prototype

**Status:** PLANNED; estimates are provisional.  
**Last updated:** 2026-12-10

This backlog contains the first 30 prototype tasks. It is a sequence of independently reviewable work items, not permission to implement all future-game systems in the prototype.

## 1. Backlog rules

- IDs are stable; do not recycle an ID when a task is removed.
- Every task must pass its stated completion check before being marked DONE.
- Dependencies must be completed or explicitly waived.
- Re-estimate when new information changes the scope.
- A task that depends on an OPEN design decision must be blocked or reduced to a safe experiment.
- The full Behavioral Loop, formal Puzzle Rules and full Profile/Timeline architecture are not prototype deliverables.

## 2. Estimate summary

| Work group | Tasks | Estimate |
|---|---:|---:|
| Sprint 0 — Project foundation | PRO-001–PRO-005 | 6–9 h |
| Sprint 1 — Player foundation | PRO-006–PRO-010 | 7–12 h |
| Sprint 2 — Interaction systems | PRO-011–PRO-016 | 11–17 h |
| Sprint 3 — Prototype gameplay | PRO-017–PRO-022 | 10–16 h |
| Sprint 4 — Audio, persistence and validation | PRO-023–PRO-030 | 12–18 h |
| **Total** | **30 tasks** | **46–72 h** |

The range is a planning estimate. It is compatible with the 30–80 hour prototype capacity but may shift with engine learning, debugging and asset preparation. Do not add scope merely to fill the estimate.

## 3. Sprint 0 — Project foundation

| ID | Task / objective | Scope and completion check | Dependencies | Estimate |
|---|---|---|---|---:|
| PRO-001 | Audit local development environment | Confirm Godot 4 installation, Git access, local repository state and available test machines. Record versions and any setup blockers. | None | 1–2 h |
| PRO-002 | Create the Godot project | Create a clean Godot 4 project in the repository. It opens without errors and launches an empty test scene. | PRO-001 | 2–3 h |
| PRO-003 | Establish repository hygiene | Add appropriate Godot/import/cache exclusions and review how project files are tracked. Do not introduce Git LFS unless asset requirements justify it. | PRO-002 | 1 h |
| PRO-004 | Create initial game folders | Add only the required initial folders for scenes, scripts, assets, data and tests. The structure is documented and not over-generalized. | PRO-002 | 1 h |
| PRO-005 | Configure project settings and InputMap | Set the initial renderer candidate, window defaults and named input actions for movement, interaction, inspection and pause. Settings are readable and testable. | PRO-002–PRO-004 | 1–2 h |

## 4. Sprint 1 — Player foundation

| ID | Task / objective | Scope and completion check | Dependencies | Estimate |
|---|---|---|---|---:|
| PRO-006 | Implement first-person controller | Create a player scene and controller with stable mouse look and basic collision-aware movement. A test scene can be navigated. | PRO-005 | 3–4 h |
| PRO-007 | Add walk and run behavior | Implement the agreed walk/run input behavior without stamina. Speeds are adjustable and can be evaluated in the test space. | PRO-006 | 1–2 h |
| PRO-008 | Configure camera behavior | Add FOV configuration and camera-bob option if feasible; motion blur remains off by default. Camera comfort is checked. | PRO-006 | 1–2 h |
| PRO-009 | Test collision and movement edge cases | Check walls, corners, doorways, slopes/steps used by the blockout and collision recovery. No unintended clipping or trapping in the test scene. | PRO-006–PRO-008 | 1–2 h |
| PRO-010 | Add pause foundation | Esc pauses and resumes the prototype reliably. Pause does not allow gameplay to continue in the background. Full settings menus are out of scope. | PRO-005–PRO-006 | 1–2 h |

## 5. Sprint 2 — Interaction systems

| ID | Task / objective | Scope and completion check | Dependencies | Estimate |
|---|---|---|---|---:|
| PRO-011 | Implement interaction target detection | Detect one valid target in the intended interaction range using a centralized interaction path. Invalid targets are ignored safely. | PRO-006, PRO-005 | 2–3 h |
| PRO-012 | Add contextual interaction prompt | Show a short action label only when a valid interaction is available; hide it when the target is invalid or out of range. | PRO-011 | 1–2 h |
| PRO-013 | Implement object pick-up | Allow a designated Manipulate object to be picked up with E. Non-manipulable props cannot be picked up. | PRO-011 | 2–3 h |
| PRO-014 | Implement controlled hold behavior | Keep a held object at a controlled camera-relative position without unrestricted rigid-body simulation. It remains stable while looking and moving. | PRO-013 | 2–3 h |
| PRO-015 | Implement inspection mode | Holding RMB enters a deliberate object inspection/rotation mode; releasing RMB returns to normal hold. Input does not leak into unrelated actions. | PRO-014, PRO-005 | 2–3 h |
| PRO-016 | Implement validated placement/release | E places/releases the held object at a valid location. Prevent placement through walls, loss of a required object or arbitrary throwing. | PRO-014–PRO-015 | 2–3 h |

## 6. Sprint 3 — Prototype gameplay

| ID | Task / objective | Scope and completion check | Dependencies | Estimate |
|---|---|---|---|---:|
| PRO-017 | Build prototype blockout | Create one main room, one corridor and one side room with an understandable route and space for the Safe Zone. | PRO-006–PRO-010 | 2–3 h |
| PRO-018 | Add representative interactable props | Add a small set of Observe, Use and Manipulate props, including at least one piece of readable evidence. All prompts and interactions are consistent. | PRO-011–PRO-016, PRO-017 | 1–2 h |
| PRO-019 | Implement one small main puzzle | Build one self-contained puzzle with a clear completion condition and no dependency on unapproved formal Puzzle Rules. A second puzzle is not included unless the first is stable. | PRO-017–PRO-018 | 3–4 h |
| PRO-020 | Author 2–4 clues/evidence pieces | Place clues that fairly support the puzzle and local atmosphere. A first-time tester can explain the reasoning after completion or the clues are revised. | PRO-019 | 1–2 h |
| PRO-021 | Demonstrate a standalone environmental change | Implement one or two authored changes to object, lighting or route state. This is a technical/experience test, not the complete Behavioral Loop. | PRO-017–PRO-018 | 2–3 h |
| PRO-022 | Add minimal prototype event/state tracking | Track only the small number of prototype conditions needed for puzzle and environment state. Do not implement the complete EDLPS or full event dependency framework. | PRO-019–PRO-021 | 1–2 h |

## 7. Sprint 4 — Audio, persistence and validation

| ID | Task / objective | Scope and completion check | Dependencies | Estimate |
|---|---|---|---|---:|
| PRO-023 | Add ambient audio | Add representative room/corridor ambience and at least one plausible positional source. Audio is tested at normal play volume. | PRO-017 | 1 h |
| PRO-024 | Add interaction audio | Add restrained feedback for selected interactions and object handling. Critical puzzle information is not audio-only. | PRO-018, PRO-023 | 1 h |
| PRO-025 | Establish the prototype Safe Zone | Add one warmer, calmer space and make its intended relief function understandable. This is the single Safe Zone for the prototype test. | PRO-017, PRO-023 | 1–2 h |
| PRO-026 | Implement a basic checkpoint | Store and restore a limited prototype checkpoint. It must not claim to implement Timeline Loop Epoch rules. | PRO-022, PRO-025 | 1–2 h |
| PRO-027 | Implement basic prototype save/load | Persist the explicitly supported prototype state, validate a successful reload and use stable identifiers for persisted entities. Full Profiles, Replay and Save Barriers are deferred. | PRO-026 | 2–3 h |
| PRO-028 | Playtest and fix blockers | Run a first-time playtest, record confusion/friction and fix blockers to the core experience. Do not add features merely because a tester asks for more content. | PRO-019–PRO-027 | 3–4 h |
| PRO-029 | Run the performance benchmark | Test an exported build on available representative hardware. Record resolution, settings, FPS/frame-time behavior, memory, load and stutter observations. | PRO-017–PRO-028 | 2–3 h |
| PRO-030 | Prepare and review prototype build | Produce a clean playable build, complete prototype acceptance checks, record known issues and obtain the developer's accept/revise decision. | PRO-028–PRO-029 | 1–2 h |

## 8. Explicitly excluded from this prototype

The following are approved full-game directions or future requirements, but are not part of the first prototype unless separately approved:

- Full five-area content and all local stories.
- Complete Behavioral Loop triggers, cycles, route logic and resolution.
- Formal Puzzle Rules and the full hint cadence.
- The full 5–6 Mandatory plus 1–2 Extra Events per area structure.
- Full Profile selection, multiple Profiles and Timeline management.
- Replay branching, immutable archives and cross-Timeline history.
- Main Loop Save Barrier and Loop Epoch invalidation.
- Complete release settings, localization and controller support.
- Final art assets, full narrative content and release packaging.

A prototype shortcut must not be documented as a final-game rule.
