# 02 — Gameplay & UX Specification

**Status:** APPROVED BASELINE (giá trị điều khiển cần prototype tuning)  
**Last updated:** 2026-12-10

## 1. Player movement

### Control baseline

| Input | Action |
|---|---|
| W / A / S / D | Move |
| Mouse | Look |
| Shift | Run |
| E | Contextual interaction / pick / place |
| Hold RMB | Inspect held object |
| Esc | Pause |

- Walk and run only as the default movement set.
- No stamina.
- No default jump or crouch; add only if a specific level design need justifies it.
- No climbing/vaulting system in the current baseline.
- Run is for traversal/rhythm, not a mandatory dodge/timed survival mechanic.
- Motion should feel predictable; avoid excessive inertia or movement lockouts.

### Initial tuning values (PROPOSED, not validated)

- Walk speed: approximately 3 m/s.
- Run speed: approximately 4.5–5 m/s.
- Default FOV: approximately 80 degrees.
- Camera bob: Off / Low / Normal.
- Motion blur: Off by default.

Tune using playtests, comfort feedback and benchmark scenes.

## 2. Interaction model

One primary contextual interaction button (E). Prompt examples:
- Open
- Examine
- Take
- Use

Only show the prompt when the target is actually interactable. Avoid outlines and icons on every decorative object.

### Object classes

- **Observe:** inspect visually/read/listen; cannot be moved.
- **Use:** operate a device, door, switch or other designed control.
- **Manipulate:** selected objects can be picked up, held, inspected and placed.

Not every prop is interactable. Avoid unrestricted physics simulation.

## 3. Controlled object manipulation

Approved direction: controlled manipulation (not free physics).

Hybrid hold/inspection UX:
1. Press E on a valid object to pick it up.
2. Object is held at a controlled position in front of camera.
3. Player can continue looking and, where appropriate, moving.
4. Hold RMB to enter inspection mode and rotate/inspect the object with mouse input.
5. Release RMB to return to normal hold mode.
6. Use E contextually to place or release at a valid location.

Constraints:
- No arbitrary throwing.
- No placing through walls or into unreachable locations.
- Use controlled placement zones or validated surfaces where appropriate.
- Prevent critical objects from becoming permanently lost.
- Do not make every object physics-interactive.
- Exact collision, rotation and placement behavior is implementation detail to test in prototype.

## 4. Environmental object ownership

To prevent confusing player changes with authored world changes, classify relevant objects:
- Player-controlled objects.
- Environment-controlled objects.
- Fixed/observe-only objects.

Environmental systems must not silently overwrite a player-controlled object's state unless a specific authored event explicitly defines the behavior and preserves progression safety.

## 5. HUD principles

Minimal HUD:
- No minimap.
- No quest markers.
- No health/stamina bars.
- No persistent objective checklist.
- No permanent inventory strip.
- Small contextual interaction prompt only when relevant.
- A small crosshair/dot may be used if needed for interaction readability.

## 6. Timer and completion UI

Timer is a neutral statistic, not a countdown, score, ranking or performance pressure mechanic.

- Never display time during gameplay.
- Never display time in Pause Menu or Settings.
- Count active gameplay only; exclude pause, settings and loading.
- Accumulate revisits to the same area.
- Persist time across save/load.
- Display area playtime only after the area is completed.
- Display total campaign playtime and per-area breakdown only at final completion.
- No medals, grades, speed ratings or leaderboard in the baseline.

### Extra Event count

After each area is completed, display the number of Ex completed in that area, e.g. `Extra Events: 1/2` or `0/2`.

- Do not reveal the total number of Ex before or during the area.
- No Ex counter in HUD, Pause or Settings.
- Ex remains optional and does not affect Main Event/campaign completion.
- Counts are saved per Timeline.

### Area completion screen — suggested content

- Area name.
- Accumulated time in that area.
- `Extra Events completed / available`.
- Continue.

### Final completion screen — suggested content

- Total Timeline completion time.
- Per-area time table.
- Per-area Ex counts may be shown with the relevant completion records.
- No score/rank/medals.

## 7. Menus

### Main Menu

- Continue
- New Game
- Settings
- Credits
- Quit

Profile selection/creation is part of the initial player flow and may be presented before the campaign menu. Exact menu flow remains to be implemented.

### Pause Menu

- Resume
- Settings
- Return to Main Menu
- Quit Game

No playtime or Ex denominator shown in pause.

### Settings categories

- **Controls:** key remapping, mouse sensitivity, invert Y.
- **Display:** resolution, fullscreen/windowed, VSync, graphics presets (Low/Medium/High), FOV.
- **Audio:** Master, Ambience, Effects, Music.
- **Accessibility:** subtitles, optional audio captions, text size, brightness, camera bob, motion blur.

Do not create a large advanced graphics menu unless testing demonstrates a need.

## 8. Accessibility

Baseline features:
- Remappable keyboard controls.
- Mouse sensitivity and invert Y.
- Subtitles.
- Optional audio captions for important audio cues.
- Text size options.
- Brightness adjustment.
- Camera bob can be reduced/disabled.
- Motion blur can be disabled; Off by default.
- Separate audio volume controls.
- Controller support planned before release.

Puzzle-critical information should not rely exclusively on a subtle sound or color distinction. Accessibility alternatives must not automatically reveal puzzle solutions.

## 9. Localization

Prepare localization-ready UI and content from the beginning:
- Do not hardcode player-facing UI strings throughout scripts.
- Allow translated text to be longer than the source.
- Use stable keys for UI strings.
- Actual launch languages remain OPEN.

## 10. UX reference policy

Use familiar patterns from successful first-person exploration games as references, not as instructions to copy an entire game's UX. Every borrowed pattern must be checked against immersion, simplicity, accessibility, performance and solo-dev cost.
