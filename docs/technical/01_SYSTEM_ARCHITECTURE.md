# System Architecture

**Status:** PROPOSED architecture direction; not a final class diagram or implementation mandate.  
**Last updated:** 2026-12-10

## 1. Architecture goals

- Keep responsibilities small and understandable for a solo developer.
- Build systems in independently testable layers.
- Keep authored content/data separate from runtime state.
- Make persistent state independent from temporary scene-tree structure.
- Use stable IDs for events and persistent world objects.
- Avoid premature abstractions and unnecessary global singletons.
- Preserve the approved game design while leaving OPEN mechanics configurable.

## 2. Logical system boundaries

| System | Primary responsibility | Important boundary |
|---|---|---|
| Player Controller | Movement, camera, collision and player input context | Does not own puzzle/event progression. |
| Interaction Controller | Detect valid target, show contextual action and dispatch an interaction | Centralizes the primary interaction flow; does not decide narrative progression. |
| Object Handling | Pick-up, controlled hold, inspection/rotation and validated placement | Applies only to selected Manipulate objects; does not enable unrestricted physics for all props. |
| Interactable Definitions | Describe Observe, Use and Manipulate behavior for authored objects | Authored configuration should be distinct from runtime object state. |
| Event/Progression | Event availability, prerequisites and completion | Detailed EDLPS rules remain governed by 03_EVENT_AND_LEVEL_PROGRESSION.md and OPEN decisions. |
| World State | Authored environmental state changes such as lighting, doors and object placement | World changes must remain physically plausible and restore consistently when persistence is implemented. |
| Puzzle Logic | Puzzle-specific conditions and completion | Formal Puzzle Rules remain OPEN; avoid a universal puzzle framework before repeated patterns exist. |
| Narrative Evidence | Documents, photos, recordings and environmental story information | Keep player-facing text localizable and protect the protagonist twist. |
| Audio | Ambient layers, positional sources and interaction feedback | Critical puzzle information requires accessibility alternatives. |
| UI | Contextual prompts, menus, pause, settings and completion screens | Does not own persistent campaign truth. |
| Persistence | Serialize and restore explicitly supported runtime state | Save data uses stable IDs and versioning, not only scene-tree node paths. |
| Profile/Timeline | Local Profiles, independent Timelines and replay branching | Full behavior is later production scope, not prototype scope. |

These are conceptual responsibilities. They do not require one script or node per row.

## 3. Data ownership

Separate three kinds of data:

### Authored configuration

Examples:
- Interactable type and action label.
- Event identifier and approved prerequisites.
- Area definition and authored world-state variants.
- Puzzle configuration and localization keys.

Authored data should not be mutated as the source of player progress at runtime.

### Runtime state

Examples:
- Whether a door is currently open.
- Whether an event is available or completed.
- Which selected object is held.
- Which puzzle conditions are currently satisfied.

Runtime state belongs to the system responsible for that behavior.

### Persistent state

Examples:
- Completed event IDs.
- Stable world-object state IDs.
- Area playtime.
- Current Loop Epoch and Main Loop Active state in the final game.
- Profile and Timeline identity in the final game.

Only explicitly required state should be serialized. Avoid storing transient values that can be reconstructed safely.

## 4. Interaction flow (conceptual)

1. The player controller provides the interaction origin and input action.
2. The interaction controller finds a valid target.
3. The target provides its available contextual action.
4. The player triggers the action.
5. The responsible interactable/object system changes its runtime state.
6. If the change affects an event or puzzle, the relevant system receives an explicit event/signal.
7. If the state is persistent, the persistence layer receives stable, serializable data.

Do not let every prop directly access every other system or create hidden circular dependencies.

## 5. Event and world-state flow

- Event definitions declare stable IDs and prerequisites.
- Runtime progression evaluates whether an event is Locked, Available, Active or Completed.
- A completed event may unlock another event or request an authored world-state change.
- World State applies the change to the relevant object/area.
- Persistence records only the required stable state.

The final event graph, Main Loop behavior and hint-cycle logic must follow developer-approved rules. The prototype only needs minimal state tracking for its own puzzle and environmental demonstration.

## 6. Persistence boundary

The prototype may implement a simple checkpoint and basic save/load test. It should still avoid coupling saved data solely to scene-tree node paths.

The full game architecture must eventually support:
- Local Player Profiles.
- Independent Campaign Timelines.
- One Checkpoint per Timeline.
- Safe Zone-only Manual Save.
- Main Loop Autosave and Loop Epoch Save Barrier.
- Immutable Area Entry Snapshots and Completion Records.
- Completed-area-only Replay branching.
- Save schema versioning and crash-safe writes.

Do not implement all of these layers in the prototype. The final implementation sequence should be based on tested persistence needs and the approved save specification.

## 7. Scene and resource strategy

Proposed direction:

- Reusable scenes for repeated props and interactables.
- Area scenes composed from modular reusable content.
- Resources or another data-driven format for stable authored configuration.
- Runtime state stored separately from authored Resource definitions.
- Stable IDs assigned to persistent objects and events.
- Avoid relying on scene-tree node order as identity.

Exact file formats, class hierarchy, autoload responsibilities and scene-loading strategy remain OPEN until early implementation provides evidence.

## 8. Global services and dependency rules

Do not create autoloads simply because a system is important. Add a global service only when its lifecycle and cross-scene responsibility are clear.

Potential candidates include audio, settings, scene transitions and persistence, but the exact autoload list is OPEN.

Prefer explicit signals, references or passed data over hidden global access when this keeps ownership clearer.

## 9. Prototype architecture constraints

The prototype should implement only what it needs:

- Player controller and camera.
- Centralized interaction detection and prompt.
- Controlled object handling.
- One small puzzle and minimal event/state tracking.
- One or two standalone environment changes.
- Basic audio.
- One Safe Zone concept and basic checkpoint/save-load test.

Do not prematurely implement the full Profile/Timeline manager, Replay, full EDLPS, formal Puzzle Manager, Main Loop Save Barrier or every eventual area system.
