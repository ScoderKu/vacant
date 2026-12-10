# 05 — Technical Direction

**Status:** PROPOSED architecture direction; final implementation must be tested in Godot 4.  
**Last updated:** 2026-12-10

## 1. Technology baseline

- Engine: Godot 4.
- Language: GDScript.
- Initial target: desktop.
- Repository language and player-facing game language: English.
- Prefer built-in Godot systems and small reusable components over custom frameworks.

## 2. Architecture principles

- Keep each system responsible for one clear domain.
- Prefer event-driven state changes over continuous polling.
- Use stable IDs for persistent objects and events.
- Separate authored data from runtime state.
- Make Save/Load independent of transient scene-tree node paths.
- Avoid premature generalization; add abstractions only when repeated use is demonstrated.
- Keep feature work small and independently testable.

## 3. Proposed core systems

| System | Responsibility |
|---|---|
| Player Controller | Movement, camera, input |
| Interaction Controller | Target detection, contextual prompt, interaction dispatch |
| Object Handling | Hold, inspection, rotation and controlled placement |
| Event Manager | Event availability, dependencies and completion |
| World State Manager | Authored environmental states and transitions |
| Puzzle Manager | Puzzle state and clue/interaction conditions |
| Narrative/Interactable Data | Documents, recordings and evidence |
| Save Manager | Checkpoint, Manual Save, autosave, Save Barrier |
| Profile/Timeline Manager | Profiles, campaigns, replay branches |
| Audio Manager | Ambient layers, interaction sounds and positional cues |
| UI Manager | Menus, prompts, accessibility and completion screens |

Detailed Behavioral Loop and Puzzle Rules remain OPEN. Architecture should support authored states and events without prematurely defining their final behavior.

## 4. Suggested project organization

~~~text
res://
├── assets/
│   ├── audio/
│   ├── materials/
│   ├── models/
│   ├── textures/
│   └── fonts/
├── scenes/
│   ├── areas/
│   ├── player/
│   ├── interactables/
│   ├── ui/
│   └── shared/
├── scripts/
│   ├── core/
│   ├── player/
│   ├── interaction/
│   ├── events/
│   ├── world_state/
│   ├── puzzles/
│   ├── narrative/
│   ├── save/
│   ├── profiles/
│   ├── audio/
│   └── ui/
├── data/
│   ├── events/
│   ├── areas/
│   ├── localization/
│   └── settings/
└── tests/
    ├── scenes/
    └── test_cases/
~~~

This is a starting proposal, not a mandatory folder structure. Adapt it to actual project growth.

## 5. Scene and resource strategy

- Use reusable scenes for repeated props and interactables.
- Use Resources or another data-driven format for event definitions and reusable configuration.
- Keep runtime state separate from authored Resource data.
- Prefer modular environments and area-level scene composition.
- Load only the area and supporting content required for the current experience.
- Do not let a scene-tree node path become the sole persistent identifier for a save record.

## 6. Input strategy

Use Godot InputMap actions rather than hardcoding key checks throughout gameplay scripts. UI should expose remappable keyboard controls and later controller mappings. Keep context-sensitive interaction centralized.

## 7. Save architecture implementation strategy

Build incrementally:
1. One Profile and one Campaign Timeline.
2. Checkpoint and Safe Zone-only Manual Save.
3. Reliable serialized event/world state.
4. Main Loop Save Barrier with crash-safe write/validate/invalidate ordering.
5. Area Entry Snapshots and Completion Records.
6. Multiple Profiles and Timeline replay branching.

Do not implement every layer before the core Save/Load flow has been tested.

## 8. Performance-aware engineering

- Avoid per-frame polling for state that changes only on events.
- Avoid unrestricted physics on decorative objects.
- Keep shader complexity modest.
- Reuse meshes, materials and scenes.
- Profile exported builds on iGPU hardware.
- Measure before optimizing; do not assume editor performance represents exported-game performance.

## 9. Development workflow

- Use feature branches.
- Make small, reviewable commits.
- Keep main stable.
- Test each feature in a dedicated test scene where practical.
- Update the related English documentation when approved design or implementation behavior changes.
- Do not merge untested code into the baseline branch.