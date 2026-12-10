# VACANT

**Familiar controls. Unfamiliar experiences.**

VACANT is a first-person psychological-horror exploration and puzzle game built around environmental behavior, connected stories, and the feeling of becoming trapped in an otherwise physically plausible world.

The project is in **Prototype Kickoff / Project Setup**. This repository is the source of truth for project-facing design, production and technical documentation. All repository documentation and all player-facing in-game text are written in **English**. Private design discussions may use Vietnamese; they are not project documentation unless deliberately translated, reviewed and approved.

## Project status

The approved design baseline is intentionally revisable. Prototype results, playtests, performance measurements and production realities may justify changes. **Approved Baseline** means the current agreed direction, not an immutable rule.

Prototype implementation is starting before all full-game design questions are resolved. The detailed Behavioral Loop and formal Puzzle Rules remain OPEN and will continue to be developed alongside the prototype. The first prototype is deliberately limited; it does not implement the complete Profile/Timeline/Replay/Save Barrier architecture.

The repository currently contains documentation and planning material. A Godot project and gameplay implementation have not yet been added to the main branch.

## Documentation

Start with the [Documentation Index](docs/README.md).

### Design baseline

| Document | Scope |
|---|---|
| [Project Charter](docs/00_PROJECT_CHARTER.md) | Vision, positioning, design pillars, scope and decision governance |
| [Game Design Document](docs/01_GAME_DESIGN.md) | High concept, narrative, five areas, art and audio direction |
| [Gameplay & UX](docs/02_GAMEPLAY_AND_UX.md) | Movement, interaction, object handling, HUD, menus and accessibility |
| [Event & Level Progression](docs/03_EVENT_AND_LEVEL_PROGRESSION.md) | Main, Mandatory and Extra Events; progression constraints |
| [Save, Profile & Timeline](docs/04_SAVE_PROFILE_TIMELINE.md) | Profiles, Campaign Timelines, Replay, Safe Zones and Save Barriers |
| [Technical Direction](docs/05_TECHNICAL_DIRECTION.md) | Godot 4 architecture and project organization proposals |
| [Performance & Compatibility](docs/06_PERFORMANCE_AND_COMPATIBILITY.md) | iGPU targets, test hardware, renderer evaluation and content budgets |
| [Production Plan](docs/07_PRODUCTION_PLAN.md) | Prototype-first process, Vertical Slice and production workflow |
| [Open Decisions](docs/08_OPEN_DECISIONS.md) | Unresolved decisions, assumptions and risks |
| [Language Policy](docs/09_LANGUAGE_POLICY.md) | Repository language, player-facing text and localization |

### Production and technical planning

- [Production Documentation](docs/production/README.md) — requirements, backlog PRO-001–PRO-030, acceptance criteria, roadmap, sprint plan and risks.
- [Technical Documentation](docs/technical/README.md) — proposed system architecture, GDScript conventions and test plan.
- [Templates](docs/templates/) — level, event, feature and task specifications.

## Core principles

- Grounded, physically plausible psychological horror.
- Distinctive but approachable gameplay and intuitive UX.
- Story and atmosphere over visual spectacle.
- Support mainstream PCs and mid-range integrated GPUs without sacrificing the experience merely to support very old hardware.
- Keep scope realistic for a solo developer.
- Treat approved decisions as a baseline that can be revised with evidence.

## Repository status

Documentation and planning are in place. The Godot project, gameplay systems, prototype and performance targets are not yet implemented or validated on the main branch.
