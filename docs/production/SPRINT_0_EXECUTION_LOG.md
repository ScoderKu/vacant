# Sprint 0 Execution Log

**Status:** IN PROGRESS  
**Last updated:** 2026-12-10  
**Branch:** chore/sprint-0-foundation

This log separates repository changes from checks that must be performed in the developer's local Windows/Godot environment. A file existing on GitHub does not prove that the local editor can open or run it.

## Audit findings

- The Godot project is integrated at the repository root.
- The tracked project.godot identifies the project as Godot 4.7 and uses GL Compatibility.
- The repository already has .gitattributes with LF normalization.
- The repository previously ignored .godot/ and /android/.
- The repository previously had no game folders, no project Main Scene and no custom gameplay InputMap actions.
- The final renderer, numeric movement tuning and several UI details remain provisional or OPEN as recorded in the design documents.

## Task status

| Task | Repository work | Local validation | Status |
|---|---|---|---|
| PRO-001 — Audit local development environment | Remote repository, branch and project configuration inspected. | Confirm installed Godot version, Git version/configuration and local test-device availability. | PARTIALLY VERIFIED |
| PRO-002 — Create the Godot project | Existing project retained; a minimal startup scene and main_scene setting added. | Open the repository-root project.godot in Godot Editor and run the Main Scene. | IMPLEMENTED; LOCAL TEST REQUIRED |
| PRO-003 — Establish repository hygiene | Ignore generated .godot/ and *.translation; keep .import files tracked; retain LF normalization and add editor defaults. | Confirm generated cache does not appear in git status after opening the project. | IMPLEMENTED; LOCAL TEST REQUIRED |
| PRO-004 — Create initial game folders | Added assets/, scenes/test/, scripts/, data/ and tests/. | Confirm the folders appear in Godot FileSystem and are writable. | IMPLEMENTED; LOCAL TEST REQUIRED |
| PRO-005 — Configure project settings and InputMap | Set project display name, startup scene, initial Compatibility candidate and the eight baseline actions. | Confirm all actions appear in Project Settings > Input Map and the key/mouse bindings are recognized. | IMPLEMENTED; LOCAL TEST REQUIRED |

## Initial InputMap actions

| Action | Default binding |
|---|---|
| move_forward | W |
| move_backward | S |
| move_left | A |
| move_right | D |
| run | Shift |
| interact | E |
| inspect_object | Right Mouse Button |
| pause | Escape |

The action names centralize input so gameplay scripts do not need to hardcode physical keys. Remapping UI is a later UX task, not part of Sprint 0.

## Renderer decision

GL Compatibility remains the initial prototype candidate because broad desktop compatibility is important. It is not marked final. Benchmark Compatibility and Mobile with the same representative 3D scene before selecting the renderer for production.

## Completion gate

Sprint 0 is complete only after the developer confirms:

- [ ] The installed Godot editor is compatible with the project's declared Godot version.
- [ ] The repository-root project opens without blocking errors.
- [ ] The bootstrap Main Scene runs.
- [ ] The eight custom InputMap actions appear with the expected bindings.
- [ ] Opening the project creates only ignored cache files; tracked source and .import metadata remain intact.
- [ ] The required initial folders appear in the Godot FileSystem.

Do not mark local validation as passed based only on the GitHub tree.
