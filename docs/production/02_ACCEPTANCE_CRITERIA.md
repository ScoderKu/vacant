# Acceptance Criteria

**Status:** PROPOSED test plan derived from the approved prototype scope.  
**Last updated:** 2026-12-10

Acceptance criteria define what must be observable before a milestone or task is considered complete. They do not authorize unapproved design mechanics.

## 1. Prototype acceptance

The prototype is accepted when all applicable criteria below pass in an exported desktop build.

### AC-PROT-01 — Playable duration and environment

- [ ] A new player can complete approximately 10–20 minutes of representative gameplay.
- [ ] The environment includes one main room, one corridor and one side room.
- [ ] The main route can be understood without quest markers or an objective checklist.
- [ ] The blockout supports the intended first-person movement and interaction tests.

### AC-PROT-02 — Player controller

- [ ] WASD movement and mouse look work consistently.
- [ ] Shift toggles/holds running according to the final input implementation chosen for the prototype.
- [ ] Collision prevents walking through intended solid geometry.
- [ ] Movement does not produce obvious jitter, unintended sliding or camera clipping in the test space.
- [ ] Walk/run speed and FOV are recorded after a basic comfort playtest.
- [ ] No stamina, jump or crouch system is added without an approved reason.

### AC-PROT-03 — Interaction

- [ ] The player can detect a valid interactable target.
- [ ] Contextual prompt appears only for a valid interaction target.
- [ ] E triggers the intended contextual action.
- [ ] Observe, Use and Manipulate behavior is clearly distinguished in the prototype.
- [ ] Invalid interactions fail safely and do not corrupt object or event state.

### AC-PROT-04 — Controlled object handling

- [ ] A selected object can be picked up.
- [ ] The object remains at a controlled position relative to the camera.
- [ ] Holding RMB enters inspection mode and supports deliberate inspection/rotation.
- [ ] Releasing RMB returns to normal hold mode.
- [ ] E places or releases the object only at an allowed location.
- [ ] The object cannot be thrown, placed through solid walls or permanently lost from required progression.

### AC-PROT-05 — Puzzle and evidence

- [ ] One small main puzzle can be completed using evidence available in the prototype.
- [ ] The puzzle contains 2–4 authored clues.
- [ ] A first-time tester can explain the reasoning after completion, or the design is revised.
- [ ] The solution does not depend on pixel hunting, arbitrary guessing or undocumented external knowledge.
- [ ] Any gameplay-critical audio/visual clue has an accessible alternative or is not made mandatory in this prototype.

### AC-PROT-06 — Environmental change

- [ ] At least one and no more than two authored environmental changes are demonstrated.
- [ ] The change is physically plausible and understandable in context.
- [ ] The change does not imply that the final Behavioral Loop rules have been decided.
- [ ] Reload behavior is either correctly restored or explicitly documented as out of scope for the prototype.

### AC-PROT-07 — Audio and atmosphere

- [ ] Ambient audio has plausible sources or an intentional environmental rationale.
- [ ] At least one interaction sound is present.
- [ ] Audio does not mask required dialogue, captions or puzzle information.
- [ ] The prototype demonstrates restrained tension rather than relying on constant loud stingers or jumpscares.

### AC-PROT-08 — Safe Zone and basic persistence

- [ ] One Safe Zone concept is present and recognizable through atmosphere/composition.
- [ ] A checkpoint can be created and restored.
- [ ] A basic save/load test restores the explicitly supported prototype state.
- [ ] Save data does not depend solely on transient scene-tree node paths.
- [ ] This prototype save implementation is clearly marked as limited; it does not claim to implement the full Profile/Timeline/Replay/Save Barrier architecture.

### AC-PROT-09 — Stability and performance

- [ ] No known blocker prevents a complete prototype playthrough.
- [ ] The exported build starts, loads the prototype and exits normally.
- [ ] Frame rate, frame-time consistency, memory and load behavior are recorded on available representative hardware.
- [ ] At minimum, one lower-bound iGPU test and one recommended iGPU test are attempted when practical.
- [ ] Performance results state resolution, settings, driver/power context and whether the test used an exported build.
- [ ] Any unsupported hardware or unresolved performance risk is recorded rather than hidden.

### AC-PROT-10 — Review package

- [ ] Known bugs and limitations are listed.
- [ ] Playtest observations are recorded.
- [ ] Estimated actual development effort is compared with the planning range.
- [ ] The developer makes an explicit decision: accept prototype, revise prototype, or stop/re-scope before Vertical Slice.

## 2. Vertical Slice acceptance

The Vertical Slice is a later milestone and is not required for the first prototype.

- [ ] A polished 10–20 minute segment communicates the intended art, sound, narrative and interaction quality.
- [ ] One complete local narrative beat is understandable without exposition overload.
- [ ] A small Main/Man/Ex structure is demonstrated only after its content and rules are approved.
- [ ] Any loop-related scenario follows developer-approved Behavioral Loop rules.
- [ ] Save/load and completion UI are tested against the intended release architecture.
- [ ] Performance targets are measured on exported builds.
- [ ] The developer accepts the quality, scope and production cost before authorizing full five-area production.

## 3. Regression rule

When a feature changes, rerun its direct tests plus any affected regressions. At minimum, changes to interaction, event state, environment state or persistence must be checked for unintended effects on already completed prototype content.
