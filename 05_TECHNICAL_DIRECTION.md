# 05 — Technical Direction

**Status:** PROPOSED architecture direction; final architecture follows design completion and prototype validation.  
**Last updated:** 2026-12-10

## 1. Technology baseline

- Engine: Godot 4.
- Language: GDScript.
- Primary platform: desktop first (Windows, macOS, Linux target direction).
- Android/iOS are later port targets, not first-phase constraints.
- External code editor: VS Code with Godot Tools may be used alongside Godot Editor. Godot remains required for scenes, nodes, resources, debugging and exported builds.

## 2. Architectural principles

- Prefer small, reusable systems over a large generic framework.
- Prefer data-driven event dependencies and stable IDs.
- Event-driven state updates; avoid polling every object every frame without a need.
- Keep scene-specific presentation separate from campaign progression/save state.
- Do not let every interactable object implement its own unrelated interaction framework.
- Avoid overengineering before a prototype proves the need.

## 3. High-level system map (proposed)

```text
Game Bootstrap
├── Profile Manager
├── Timeline / Campaign Manager
├── Save Manager
├── Settings / Input Manager
└── Area Loader
    └── Current Area
        ├── Player Controller
        │   ├── Camera
        │   └── Interaction Controller
        ├── Interactable Objects
        │   ├── Observe
        │   ├── Use
        │   └── Hold / Inspect / Place
        ├── Event / Progression Manager
        │   ├── Main Event
        │   ├── Mandatory Events
        │   └── Extra Events
        ├── Environment State Manager
        ├── Audio / Ambience
        └── UI
```

This is an architectural direction, not a mandatory exact node tree.

## 4. Proposed system responsibilities

### Player Controller

- Movement, camera, input state and basic movement comfort options.
- Avoid combat/health/stamina responsibilities.

### Interaction Controller

- Detect valid target in front of camera (e.g. RayCast3D).
- Evaluate distance and target availability.
- Display a contextual action label.
- Dispatch interaction through a common interface/signal.

### Hold / Inspection / Placement

- Controlled held-object anchor in front of camera.
- Inspection mode for rotation.
- Validated placement points/surfaces.
- Collision checks to prevent clipping/unreachable drops.

### Event / Progression Manager

- Owns Main/Man/Ex state and dependencies.
- Uses stable event IDs.
- Receives completion signals from gameplay components.
- Does not derive progression solely from a scene's current node layout.

### Environment State Manager

- Stores authored world-state changes.
- Applies changes deterministically.
- Differentiates player-controlled and environment-controlled objects.
- Never silently invalidates required progression.

### Save Manager

- Serializes Profile, Timeline, event state, environment state, playtime and save epoch.
- Enforces checkpoint/manual/loop barrier/replay archive rules.
- Uses versioned save data and crash-safe writes.

### Audio Manager

- Controls ambience, effects and music categories.
- Supports positional and environmental audio.
- Supports optional audio captions for relevant cues.

## 5. Godot implementation direction

Potential built-in tools/components (choose as needed during prototype):
- `CharacterBody3D` for the first-person player controller.
- `Camera3D` for view control.
- `RayCast3D` for contextual interaction detection.
- `Area3D` for trigger/overlap detection where appropriate.
- `Marker3D` for held-object anchors or placement points.
- `InputMap` for action bindings and remapping.
- Resources or data files for event definitions and dependencies.
- `user://` for local save/config data.

Do not interpret this list as a requirement to use all nodes or classes in every feature.

## 6. Project organization (proposed)

```text
res://
├── scenes/
│   ├── core/
│   ├── player/
│   ├── interactables/
│   ├── ui/
│   └── areas/
├── scripts/
│   ├── core/
│   ├── player/
│   ├── interaction/
│   ├── events/
│   ├── environment/
│   ├── save/
│   ├── audio/
│   └── ui/
├── resources/
│   ├── events/
│   ├── settings/
│   └── audio/
├── assets/
│   ├── models/
│   ├── materials/
│   ├── textures/
│   ├── audio/
│   └── fonts/
└── localization/
```

Refine folder boundaries as the prototype reveals natural ownership. Avoid creating empty abstraction layers solely to match a diagram.

## 7. Code and collaboration conventions

- One independently testable feature per branch/change set where practical.
- Small commits with clear messages.
- Do not edit `main` directly for experimental features; use feature branches.
- Test in Godot after each meaningful change.
- Document public signals, event IDs and save schema changes.
- Avoid large unreviewed code dumps.
- Keep a clear distinction between design proposals and implemented/validated behavior.

## 8. Architecture items not yet final

- Exact autoload/singleton list.
- Exact scene ownership and dependency injection strategy.
- Event data Resource format versus JSON/config files.
- Detailed save file format, encryption/checksum strategy and migration code.
- Exact UI scene hierarchy.
- Final renderer choice.
- Detailed Behavioral Loop and Puzzle Rules implementation.

These should be decided incrementally after the remaining gameplay design is complete.
