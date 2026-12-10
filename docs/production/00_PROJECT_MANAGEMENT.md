# Project Management & Working Agreement

**Status:** APPROVED PROCESS BASELINE; individual estimates and implementation choices remain provisional.  
**Last updated:** 2026-12-10

## 1. Project context

VACANT is a solo-developed Godot 4 first-person psychological-horror exploration and puzzle game. The developer's immediate priority is a 10–20 minute prototype. The project must remain small enough to build, test and review incrementally.

Planning constraints:

| Item | Current planning baseline |
|---|---|
| Prototype playtime | 10–20 minutes |
| Prototype effort | Approximately 30–80 hours |
| Initial schedule | Approximately 2–4 weeks; planning target, not a promise |
| Weekly availability | Approximately 15–20 hours |
| Initial budget | Approximately EUR 500–1,500, spent in stages |
| Full game target | Approximately 3–4 hours across five areas |
| Earlier full-game effort estimate | Approximately 900–1,450 hours; provisional and to be re-estimated after the Vertical Slice |
| Development model | Solo developer, with AI-assisted planning and implementation reviewed incrementally |
| Source of truth | This GitHub repository |

The prototype estimate is a timebox. If work approaches the upper limit, reduce optional polish or scope rather than expanding the prototype indefinitely.

## 2. Current production strategy

Start implementation now using decisions that are already approved. Continue design discussions alongside implementation.

This means:

- Do not wait for every full-game design question to be resolved before creating the Godot project.
- Build a small, representative prototype with a deliberately limited feature set.
- Keep the Behavioral Loop and formal Puzzle Rules OPEN until the developer has defined them.
- Use isolated environmental state changes in the prototype; do not present them as the final Main Loop.
- Validate foundational technology before committing to the five-area production scope.
- Do not begin full content production before the Vertical Slice has been reviewed and accepted.

## 3. Source-of-truth hierarchy

Use the following order when information differs:

1. The developer's latest explicit decision in the project conversation.
2. The latest approved and updated specification in this repository.
3. A validated prototype result explicitly accepted by the developer.
4. A proposal, estimate or implementation assumption.

A proposal or code implementation does not automatically become an approved design decision. If implementation evidence suggests a change, document the evidence and request a decision before changing the baseline.

## 4. Language and communication

- Repository documentation, code comments, GitHub Issues/PRs/commit messages and player-facing content are written in English.
- Private design discussions may be in Vietnamese.
- Use stable technical terminology across documents and code.
- Do not put private Vietnamese discussion into the repository without deliberate translation and review.

See 09_LANGUAGE_POLICY.md.

## 5. Work breakdown and task discipline

Each task must have:

- Stable task ID.
- Clear objective and player/project value.
- Included and excluded scope.
- Dependencies.
- Estimate or explicit note that it is not estimated.
- Observable acceptance checks.
- Test evidence where relevant.
- Links to related design or technical decisions.

The Markdown Product Backlog is the current planning source of truth. GitHub Issues may be created later for tasks that need separate discussion or review, but no additional tracking service is required to begin.

### Working cycle

1. Select one task whose dependencies are satisfied.
2. Read the relevant design and technical specifications.
3. Confirm the smallest useful behavior and task acceptance checks.
4. Implement only that task's scope.
5. Test the normal path and relevant edge cases.
6. Review regressions, performance, accessibility and save-state impact where applicable.
7. Commit the work on a feature branch.
8. Update documentation if behavior or an approved decision changed.

Avoid implementing multiple unrelated systems in one large change. Prefer small, reviewable diffs over large unverified code dumps.

## 6. Git workflow

- Keep main stable; do not develop directly on main.
- Use a separate branch for each task or tightly related task group.
- Suggested branch naming: feature/PRO-006-player-controller, fix/PRO-014-held-object-follow, docs/update-open-decisions.
- Use concise commit messages with a clear scope, for example: feat(player): add basic first-person movement.
- Open a Pull Request for significant changes or changes crossing system boundaries.
- Run the relevant tests before requesting review.
- Do not merge a change until it has been reviewed and accepted by the developer.
- Keep generated/imported assets and large binary files under deliberate version-control rules; decide Git LFS only when actual asset needs justify it.

## 7. Definition of Ready

A task is Ready when:

- Its purpose is clear.
- The task does not depend on an unresolved decision unless it is explicitly an isolated experiment.
- Its scope and exclusions are understood.
- Dependencies are completed or available.
- Acceptance checks can be observed.
- Required references or assets are identified.

If a task depends on an OPEN decision, split out a safe prototype/experiment or mark the task BLOCKED. Do not invent the missing design rule.

## 8. Definition of Done

A task is Done when:

- Its stated acceptance checks pass.
- The feature behaves correctly in its intended test scene or build.
- Relevant edge cases have been checked.
- No known regression violates the approved baseline.
- Code and project-facing text are in English.
- Documentation is updated when necessary.
- The change is committed on a feature branch and reviewed before merge.

A task is not automatically Validated just because it works in the editor. Performance-sensitive work must be checked in an exported build on representative hardware.

## 9. Estimation policy

Estimates are ranges, not commitments. They represent focused development time and may exclude learning, unexpected engine issues, asset creation, long playtest sessions or rework.

Re-estimate when:

- A task reveals unknown engine behavior.
- The proposed design is more complex than expected.
- Reuse is lower than expected.
- A feature creates save/load or accessibility requirements not included in the original scope.

Record actual effort when useful, but do not optimize the project around task velocity metrics.

## 10. Scope-change control

Before adding or expanding a feature, answer:

- Which approved player need or project requirement does it support?
- Can an existing system already provide the behavior?
- What is the implementation and QA cost for one developer?
- Does it affect save data, Timeline isolation, accessibility or performance?
- Can it be deferred until after the prototype or Vertical Slice?

Changes to approved baseline decisions must be reviewed, accepted by the developer, reflected in all affected documents and recorded in CHANGELOG.md.
