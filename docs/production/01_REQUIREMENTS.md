# Project Requirements

**Status:** Derived from APPROVED BASELINE; prototype measurements remain OPEN until tested.  
**Last updated:** 2026-12-10

This document converts existing design decisions into traceable requirements. It is not a second Game Design Document. Refer to the linked specification for the full context.

## 1. Requirement status

- **BASELINE** — derived from an explicitly agreed direction.
- **OPEN** — the requirement area is recognized, but its detailed rule is unresolved.
- **PROPOSED** — a candidate implementation direction; not a mandatory solution.
- **DEFERRED** — intentionally outside the current prototype.
- **VALIDATED** — supported by repeatable test evidence and accepted by the developer.

## 2. Product and experience requirements

| ID | Requirement | Status | Source |
|---|---|---|---|
| REQ-PROD-01 | The game shall be a 3D first-person psychological-horror exploration and puzzle experience. | BASELINE | 00_PROJECT_CHARTER |
| REQ-PROD-02 | The full campaign shall target five connected areas and approximately 3–4 hours of typical playtime. | BASELINE | 00_PROJECT_CHARTER, 01_GAME_DESIGN |
| REQ-PROD-03 | The first playable prototype shall target 10–20 minutes and prove the core experience rather than broad content quantity. | BASELINE | 00_PROJECT_CHARTER, 07_PRODUCTION_PLAN |
| REQ-PROD-04 | The project shall be developed with Godot 4 and GDScript, desktop first. | BASELINE | 00_PROJECT_CHARTER, 05_TECHNICAL_DIRECTION |
| REQ-PROD-05 | The game shall remain feasible for a solo developer through reusable systems and controlled content scope. | BASELINE | 00_PROJECT_CHARTER |

## 3. Creative and narrative requirements

| ID | Requirement | Status | Source |
|---|---|---|---|
| REQ-DES-01 | Environmental unease shall remain physically plausible. Supernatural entities, impossible geometry, teleportation, portals and literal spatial/reality distortion are excluded from the current direction. | BASELINE | 00_PROJECT_CHARTER, 01_GAME_DESIGN |
| REQ-DES-02 | The experience shall create unease through plausible inconsistencies in objects, routes, lighting, sounds, documents, access and procedures. | BASELINE | 01_GAME_DESIGN |
| REQ-DES-03 | The five areas shall contain connected local stories that imply a larger institutional system without fully explaining it. | BASELINE | 01_GAME_DESIGN |
| REQ-DES-04 | Story delivery shall rely primarily on environmental evidence such as photographs, records, notices, newspapers, recordings and object placement rather than lengthy exposition. | BASELINE | 01_GAME_DESIGN |
| REQ-DES-05 | The protagonist's possible former voluntary participation in Internal Operations and later removal from records shall remain concealed until the final sequence. | BASELINE | 01_GAME_DESIGN |
| REQ-DES-06 | The ending shall preserve ambiguity and shall not fully explain the larger conspiracy. The intended final line is “Did you really leave?” | BASELINE | 01_GAME_DESIGN |
| REQ-DES-07 | The game shall emphasize loneliness, melancholy, restrained uncanny repetition and relief after finding a way forward. | BASELINE | 01_GAME_DESIGN |
| REQ-DES-08 | No visible character is planned in the current narrative direction; story information is delivered through places, objects and recorded or written traces. | BASELINE | Prior approved narrative direction; confirm against future content proposals |

## 4. Player control and interaction requirements

| ID | Requirement | Status | Source |
|---|---|---|---|
| REQ-UX-01 | The default input baseline shall use WASD movement, mouse look, Shift to run, E for contextual interaction and Esc to pause. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-UX-02 | The default movement set shall not include stamina, jumping, crouching or a climbing/vaulting system unless a specific approved level need justifies a change. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-UX-03 | Interactions shall use one primary contextual action and show prompts only when the targeted object is interactable. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-UX-04 | Interactable objects shall be deliberately classified as Observe, Use or selected Manipulate objects; decorative props shall not all become physics objects. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-UX-05 | Selected objects shall use controlled pick-up, hold, RMB inspection/rotation and validated placement rather than unrestricted throwing or free physics. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-UX-06 | HUD shall remain minimal: no minimap, quest markers, health/stamina bars, persistent objective checklist or permanent inventory strip. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-UX-07 | Player-facing numeric movement and camera values shall be tuned through prototype tests; initial values are provisional. | OPEN / VALIDATE | 02_GAMEPLAY_AND_UX |

## 5. Event and progression requirements

| ID | Requirement | Status | Source |
|---|---|---|---|
| REQ-EVT-01 | Each full-game area shall target exactly one Main Event, 5–6 Mandatory Events and 1–2 optional Extra Events. | BASELINE | 03_EVENT_AND_LEVEL_PROGRESSION |
| REQ-EVT-02 | Extra Events shall never block Main Event or campaign completion. | BASELINE | 03_EVENT_AND_LEVEL_PROGRESSION |
| REQ-EVT-03 | Main Event shall resolve at a fixed Main Location after all required Mandatory Events and its final condition are satisfied. | BASELINE | 03_EVENT_AND_LEVEL_PROGRESSION |
| REQ-EVT-04 | Visiting the Main Location before the required Mandatory Event threshold shall not activate the Main Loop. | BASELINE | 03_EVENT_AND_LEVEL_PROGRESSION |
| REQ-EVT-05 | Whether exactly 50% Mandatory completion satisfies the activation threshold remains undecided. | OPEN | 03_EVENT_AND_LEVEL_PROGRESSION, 08_OPEN_DECISIONS |
| REQ-EVT-06 | Main Loop activation shall persist and trigger a Save Barrier; remaining Mandatory and intended Extra Events must remain completable and the Safe Zone reachable. | BASELINE constraint; mechanics OPEN | 03_EVENT_AND_LEVEL_PROGRESSION, 04_SAVE_PROFILE_TIMELINE |
| REQ-EVT-07 | Detailed Behavioral Loop triggers, cycles, world changes, routes, actions and resolution rules shall not be implemented as final behavior until approved. | OPEN | 08_OPEN_DECISIONS |
| REQ-EVT-08 | Hints shall use three gradual strengths and trigger only after thresholds of completed failed loop-resolution cycles, with gaps between stages. Exact counts remain OPEN. | BASELINE direction; counts OPEN | 03_EVENT_AND_LEVEL_PROGRESSION |
| REQ-EVT-09 | Formal Puzzle Rules, clue standards, failure definitions and difficulty progression remain OPEN. | OPEN | 08_OPEN_DECISIONS |

## 6. Save, Profile and Timeline requirements

| ID | Requirement | Status | Source |
|---|---|---|---|
| REQ-SAVE-01 | Local Player Profiles shall isolate campaigns, Timelines, saves and statistics. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-02 | Each Timeline shall have independent linear progression, playtime, checkpoint and manual saves. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-03 | Each Timeline shall have exactly one current Checkpoint, automatically overwritten by the next Checkpoint. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-04 | Manual Save shall be permitted only in the single Safe Zone in each area; multiple independent Manual Save files per Timeline are allowed. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-05 | Main Loop activation shall create and validate a new autosave before invalidating earlier Checkpoint and Manual Save files from the prior Loop Epoch in the current Timeline. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-06 | A failed or interrupted Loop Autosave shall not delete older valid saves. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-07 | Replay shall be available only for completed areas and shall create a new independent Timeline from the relevant Area Entry Snapshot. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-08 | Replay shall not merge progress, choices, event states, environment states or statistics between Timelines. | BASELINE | 04_SAVE_PROFILE_TIMELINE |
| REQ-SAVE-09 | Full Profile/Timeline/Replay/Save Barrier behavior is not a requirement for the first prototype; only a deliberately limited prototype save/load test is planned. | DEFERRED for prototype | 07_PRODUCTION_PLAN, 05_SPRINT_PLAN |

## 7. UX, accessibility and localization requirements

| ID | Requirement | Status | Source |
|---|---|---|---|
| REQ-UX-08 | Main Menu, Pause Menu and settings shall follow the approved minimal menu categories. | BASELINE direction | 02_GAMEPLAY_AND_UX |
| REQ-UX-09 | The timer shall not appear during gameplay, Pause or Settings; active gameplay time shall exclude pause, settings and loading. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-UX-10 | Area time and Extra Event totals shall be revealed only after area completion; total and per-area time shall appear at final completion. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-ACC-01 | Keyboard remapping, mouse sensitivity, invert Y, subtitles, text sizing, brightness, camera bob control and motion-blur disable shall be supported in the release direction. | BASELINE direction | 02_GAMEPLAY_AND_UX |
| REQ-ACC-02 | Puzzle-critical information shall not depend exclusively on subtle audio or color; alternatives shall preserve the reasoning challenge. | BASELINE | 02_GAMEPLAY_AND_UX |
| REQ-ACC-03 | Controller support is planned before release, but its detailed mapping and validation remain OPEN. | BASELINE direction; details OPEN | 02_GAMEPLAY_AND_UX, 08_OPEN_DECISIONS |
| REQ-LOC-01 | Repository and player-facing game content shall be authored in English and be localization-ready from the beginning. | BASELINE | 09_LANGUAGE_POLICY |
| REQ-LOC-02 | Additional launch languages have not been selected. | OPEN | 09_LANGUAGE_POLICY |

## 8. Art, audio and technical requirements

| ID | Requirement | Status | Source |
|---|---|---|---|
| REQ-ART-01 | The visual direction shall use a restrained late-1980s/1990s analog look, muted colors, worn materials and subtle effects. | BASELINE | 01_GAME_DESIGN |
| REQ-AUD-01 | Ambient sound, plausible sound sources, positional cues, silence and interaction audio shall be designed early rather than postponed to final polish. | BASELINE | 01_GAME_DESIGN |
| REQ-PERF-01 | The primary compatibility direction shall focus on mainstream PCs and mid-range iGPUs, not extremely weak machines. | BASELINE | 06_PERFORMANCE_AND_COMPATIBILITY |
| REQ-PERF-02 | UHD 620-class 720p/30 Low and Radeon 660M-class 1080p/60 Low–Medium are provisional development targets, not published system requirements. | PROPOSED / VALIDATE | 06_PERFORMANCE_AND_COMPATIBILITY |
| REQ-PERF-03 | Compatibility and Mobile renderers shall be benchmarked using the same representative scene before renderer selection. | BASELINE process | 06_PERFORMANCE_AND_COMPATIBILITY |
| REQ-PERF-04 | Low settings shall preserve gameplay-critical clues, object readability and puzzle information. | BASELINE | 06_PERFORMANCE_AND_COMPATIBILITY |
| REQ-PERF-05 | The initial installation-size target is approximately 3–5 GB; reassess when approaching or exceeding 8 GB. | PROPOSED target | 06_PERFORMANCE_AND_COMPATIBILITY |

## 9. Prototype-specific requirements

The prototype shall validate:

- First-person movement and camera comfort.
- Contextual interaction.
- One controlled object pick-up/hold/inspect/place flow.
- A small, readable puzzle with 2–4 clues.
- One or two standalone authored environmental changes.
- Ambient and interaction audio.
- One Safe Zone concept.
- A basic checkpoint and save/load test.
- A short playtest and exported-build performance check.

The prototype shall not attempt to validate the entire campaign, all five area stories, the final Behavioral Loop, the full Profile/Timeline/Replay architecture, or the complete Save Barrier.

See 02_ACCEPTANCE_CRITERIA.md and 03_PRODUCT_BACKLOG.md.
