# Test Plan

**Status:** PROPOSED test strategy; exact automated test framework remains OPEN.  
**Last updated:** 2026-12-10

## 1. Test objectives

- Detect gameplay regressions early.
- Verify interaction and progression behavior in small test scenes.
- Protect persistence and Timeline isolation in later milestones.
- Confirm that critical clues remain readable and accessible.
- Measure performance in exported builds on representative hardware.
- Keep testing practical for a solo developer.

## 2. Test levels

### Script-level tests

Test small pieces of deterministic logic where practical, such as:
- Walk/run input state calculations.
- Event prerequisite evaluation.
- Puzzle condition evaluation.
- Save data validation and serialization.
- Time accumulation rules.

The project has not selected an automated test framework. Use straightforward manual or small automated checks until a framework decision is justified.

### Scene/integration tests

Use dedicated test scenes for:
- Player controller and collision.
- Interaction target detection and prompts.
- Object pick-up, hold, inspection and placement.
- Puzzle flow and clue visibility.
- Environment state changes.
- Audio source and positional behavior.
- Save/load restoration.

### Playtests

A first-time player should test the prototype without verbal hints from the developer. Record:
- Where the player hesitates or becomes confused.
- Which evidence the player notices.
- Whether the puzzle reasoning is understandable.
- Whether controls and object handling feel predictable.
- Whether environmental changes create curiosity or arbitrary frustration.
- Whether the Safe Zone provides a noticeable emotional pause.

Do not interpret one playtest as definitive proof. Record observations and repeat tests after meaningful changes.

### Performance tests

Use exported builds, not only the editor. Record:
- Device and CPU/GPU.
- RAM configuration.
- Operating system and graphics driver where practical.
- Renderer.
- Resolution and quality settings.
- Average FPS and 1% lows when measurable.
- Frame-time spikes/stutter.
- System RAM and shared GPU memory.
- Load times and behavior after 10–15 minutes.

## 3. Prototype test cases

| Test ID | Test | Expected result |
|---|---|---|
| TEST-PRO-001 | Launch the exported build and load the prototype | Application starts and enters the prototype without a blocking error. |
| TEST-PRO-002 | Navigate the blockout | Player can traverse the main room, corridor and side room without collision traps. |
| TEST-PRO-003 | Pause and resume | Gameplay stops while paused and resumes correctly. |
| TEST-PRO-004 | Look at a non-interactable prop | No actionable prompt appears and E does not trigger an unintended action. |
| TEST-PRO-005 | Target a valid interactable | Correct contextual prompt appears and disappears when target becomes invalid. |
| TEST-PRO-006 | Pick up a Manipulate object | Only the intended object is picked up. |
| TEST-PRO-007 | Move and look while holding object | Object remains controlled and does not jitter excessively or clip through walls in the test path. |
| TEST-PRO-008 | Enter and leave inspection mode | RMB enters inspection; releasing it returns to normal hold mode. |
| TEST-PRO-009 | Place object at valid and invalid locations | Valid placement succeeds; invalid placement is rejected safely. |
| TEST-PRO-010 | Complete the prototype puzzle | Required evidence supports the solution and the puzzle reaches its completion state. |
| TEST-PRO-011 | Trigger an authored environment change | Intended change occurs once and does not corrupt other runtime state. |
| TEST-PRO-012 | Listen to ambient and interaction audio | Audio is audible, spatially plausible and does not obscure critical information. |
| TEST-PRO-013 | Save and reload prototype state | Supported state is restored consistently; unsupported state is documented. |
| TEST-PRO-014 | Complete a first-time playtest | Playtest notes and blocking issues are recorded. |
| TEST-PRO-015 | Run an exported build on representative hardware | Performance observations are recorded with device and settings context. |

## 4. Later progression and persistence tests

These are required for later milestones, not for the first prototype.

- Enter Main Location below threshold: Main Loop does not activate.
- Enter Main Location after threshold: Main Loop activates exactly once.
- Precisely 50% Mandatory completion follows the developer-approved threshold rule.
- Save/load immediately after activation preserves Main Loop Active state.
- The autosave is verified before older saves are invalidated.
- A failed/interrupted autosave preserves the previous valid saves.
- Every remaining Mandatory Event remains completable during Main Loop Active.
- The Safe Zone remains reachable during Main Loop Active.
- Ex never becomes an accidental Main Event prerequisite.
- Failed loop-resolution cycles do not retrigger the Save Barrier.
- Manual Save remains restricted to the single Safe Zone per area.
- Profiles and Timelines cannot load or overwrite one another's data.
- Replay can start only from a completed area and a new Timeline.
- Replay inherits earlier areas as immutable history and replays the selected area from its Entry Snapshot.
- Area Entry Snapshots and Completion Records survive Loop Epoch barriers.

Do not implement or mark these tests Passed until the required design rules exist.

## 5. Performance test matrix

| Hardware | Role | Initial target / test intention |
|---|---|---|
| Intel UHD 620, i5-8625U, 16 GB dual-channel | Lower-bound iGPU reference | Provisional 720p / 30 FPS Low target |
| AMD Radeon 660M, Ryzen 5 6600H, 32 GB dual-channel | Recommended iGPU reference | Provisional 1080p / 60 FPS Low–Medium target |
| Intel HD 4000, i7-3520M, 8 GB single-channel | Legacy compatibility/stress | Observe compatibility; not a primary design anchor |
| Intel UHD 600, Celeron N4020, 4 GB | Very-low-end smoke test | Optional smoke test only; do not constrain design around it |
| GeForce GT 730 1 GB GDDR5 | Legacy discrete GPU test | Compatibility/stability observation |
| GeForce GTX 970 | Older discrete GPU reference | Performance observation |
| RTX 2070 SUPER 8 GB, Ryzen 7 1700, 32 GB | Development/high-end reference | Compare quality and performance behavior |

Targets remain provisional until repeatable exported-build testing is complete.

## 6. Test evidence and bug reporting

For each meaningful test, record:
- Test ID and build/commit.
- Device and settings when performance-related.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity and whether it blocks the task.
- Screenshot/video/log only when useful.
- Pass/fail and follow-up task ID.

Do not mark a task Validated when its test evidence is missing or the test was run only on a materially different setup.

## 7. Regression triggers

Run relevant regression tests after changes to:
- Player movement/collision.
- Interaction targeting and input.
- Object holding and placement.
- Event prerequisites or completion.
- World-state changes.
- Audio clues.
- Save/load or persistent identifiers.
- Profile/Timeline/Replay/Save Barrier behavior in later phases.

## 8. Open testing decisions

- Automated test framework (if any).
- How to capture reliable 1% lows on each device.
- Which final minimum/recommended system requirements to publish.
- Exact renderer selection and per-renderer test matrix.
