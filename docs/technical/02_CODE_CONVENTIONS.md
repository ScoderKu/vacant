# Code Conventions

**Status:** PROPOSED starting convention; confirm or revise during the first implementation tasks.  
**Last updated:** 2026-12-10

These conventions are intended to keep a solo-developed GDScript project readable and maintainable. They are not a substitute for Godot's language rules or project-specific evidence.

## 1. Language

- Use GDScript for gameplay code unless a reviewed requirement justifies another language.
- Write code comments, identifiers, debug messages and project-facing text in English.
- Use Godot InputMap actions instead of scattering hardcoded key checks through gameplay scripts.
- Do not hardcode player-facing text in gameplay logic; use localization-ready keys for UI and narrative content.

## 2. Naming

Proposed naming style:

| Element | Convention | Example |
|---|---|---|
| Script / scene / resource file | snake_case | player_controller.gd |
| Variable | snake_case | walk_speed |
| Function | snake_case | set_world_state() |
| Signal | snake_case | interaction_started |
| Class name | PascalCase | InteractionController |
| Enum type/member | PascalCase type; consistent named members | InteractionType |
| Constant | CONSTANT_CASE | DEFAULT_FOV |
| InputMap action | snake_case | move_forward |

Choose descriptive names that communicate responsibility. Avoid unexplained abbreviations except established project terms such as M, Man and Ex in internal content data.

## 3. GDScript structure

Recommended script order:

1. @tool or class_name, only when needed.
2. extends.
3. Signals.
4. Enums and constants.
5. @export variables.
6. Other member variables.
7. @onready references.
8. Built-in lifecycle methods.
9. Public methods.
10. Private/helper methods.

Use static typing where it improves clarity and catches mistakes. Prefer explicit return types for reusable methods and system boundaries.

Use @export for values that designers/developers need to tune in the Inspector. Do not expose every internal variable.

## 4. Responsibility and coupling

- Keep one clear primary responsibility per script/component.
- Avoid very large scripts that own unrelated player, puzzle, UI and save logic.
- Avoid direct references that create circular dependencies between systems.
- Use signals for meaningful state notifications, not as a replacement for understandable direct calls.
- Do not add a generic framework until at least two or more real use cases justify it.
- Do not create an autoload without a clear lifecycle and ownership reason.

## 5. Runtime state and persistence

- Keep authored configuration separate from runtime state.
- Use stable IDs for events and persistent world objects.
- Do not use scene-tree position/order as a persistent identifier.
- Do not serialize Node references or assume a saved node path will remain stable after refactoring.
- Add a save schema version when persistent formats are introduced.
- Treat save data as untrusted input: validate identifiers, types, ownership and version before applying it.

## 6. Error handling and debugging

- Fail safely when an interaction target is invalid or missing.
- Use clear error messages that identify the responsible system and object/event ID.
- Avoid silently swallowing errors in persistence or progression.
- Remove noisy temporary debug output before a milestone build; keep useful warnings/errors.
- Do not use runtime assertions as a substitute for player-facing recovery behavior.

## 7. Scenes and assets

- Name scenes and scripts consistently.
- Prefer reusable scenes for repeated interactables and props.
- Avoid unnecessary nested scenes or abstractions that make ownership hard to trace.
- Keep asset naming, import settings and folder placement consistent.
- Do not commit generated cache folders.
- Decide Git LFS only after actual large binary asset needs are known.

## 8. Review checklist

Before a code change is marked Done:

- [ ] The code follows the task scope.
- [ ] Naming and typing are consistent.
- [ ] State ownership is clear.
- [ ] Error and invalid-input behavior is deliberate.
- [ ] Input uses centralized actions where appropriate.
- [ ] Persistent identifiers are stable where required.
- [ ] No unrelated feature was added.
- [ ] Relevant tests pass.
- [ ] Comments and player-facing text are in English.

The conventions may be revised after the first few scripts reveal what is practical in this project. Record an approved convention change in CHANGELOG.md.
