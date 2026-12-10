# VACANT Documentation Index

**Documentation baseline:** v1.3  
**Last updated:** 2026-12-10  
**Project stage:** Prototype kickoff / Sprint 0

## Reading order

1. Read the Project Charter for the product vision and constraints.
2. Read the Game Design and Gameplay & UX documents for the intended player experience.
3. Read Event & Level Progression and Save, Profile & Timeline for campaign progression and persistence rules.
4. Read Technical Direction and Performance & Compatibility for the technical baseline.
5. Read Open Decisions before implementing any unresolved mechanic.
6. Read Production documentation for requirements, backlog, roadmap, acceptance checks and current execution status.
7. Read Technical documentation for proposed architecture, code style and tests.
8. Use the templates when authoring individual levels, events, features or tasks.

## Decision status conventions

- **APPROVED BASELINE** — Explicitly approved and used as the current project direction. It may be revised when evidence or production needs justify a change.
- **PROPOSED** — A suggested design or technical approach that has not been approved as a final decision.
- **OPEN** — Not yet decided. Do not treat assumptions as requirements.
- **PLANNED** — Accepted as a task to attempt, not yet completed.
- **VALIDATED** — Tested through a prototype, playtest or measured performance result and accepted by the developer. Documentation alone does not make a decision validated.
- **DEFERRED** — Intentionally postponed to a later stage.

## Source of truth and change management

- The numbered documents directly under docs/ contain the approved design baseline and its open decisions.
- docs/production/ translates the baseline into tasks, requirements, estimates, milestones and acceptance criteria.
- docs/technical/ contains proposed architecture, code conventions and test guidance.
- If documents conflict, the latest explicit developer-approved decision takes precedence. Update conflicting documents afterward.
- Detailed **Behavioral Loop** rules and formal **Puzzle Rules** remain OPEN. The documents record only agreed high-level constraints and must not invent missing rules.
- The exact Main Location threshold at precisely 50% Mandatory completion remains OPEN.
- Prototype implementation may begin while design is ongoing. Temporary prototype behavior must not be presented as a final-game rule.
- All repository documentation and player-facing game content are authored in English. See the Language Policy.

## Design baseline

- [Project Charter](00_PROJECT_CHARTER.md) — vision, positioning, design pillars, scope and decision governance.
- [Game Design](01_GAME_DESIGN.md) — high concept, narrative, five areas, art and audio direction.
- [Gameplay & UX](02_GAMEPLAY_AND_UX.md) — movement, interaction, object handling, HUD, menus and accessibility.
- [Event & Level Progression](03_EVENT_AND_LEVEL_PROGRESSION.md) — Main, Mandatory and Extra Events; progression constraints and hint direction.
- [Save, Profile & Timeline](04_SAVE_PROFILE_TIMELINE.md) — Profiles, Campaign Timelines, Replay, Safe Zones and Save Barriers.
- [Technical Direction](05_TECHNICAL_DIRECTION.md) — Godot 4 architecture and project organization proposals.
- [Performance & Compatibility](06_PERFORMANCE_AND_COMPATIBILITY.md) — iGPU targets, test hardware, renderer evaluation and content budgets.
- [Production Plan](07_PRODUCTION_PLAN.md) — immediate prototype-first process and later production gates.
- [Open Decisions](08_OPEN_DECISIONS.md) — unresolved decisions, assumptions and risks.
- [Language Policy](09_LANGUAGE_POLICY.md) — repository language, player-facing text and localization.

## Production documentation

See [Production Documentation](production/README.md) for:
- Project management and working agreement.
- Traceable project requirements.
- Prototype acceptance criteria.
- Product backlog PRO-001–PRO-030.
- Roadmap and milestone gates.
- Initial sprint plan.
- [Sprint 0 Execution Log](production/SPRINT_0_EXECUTION_LOG.md).
- Production risk register.

## Technical documentation

See [Technical Documentation](technical/README.md) for:
- Proposed system architecture.
- Proposed GDScript code conventions.
- Test plan and prototype test cases.

## Templates

- [Level Design](templates/LEVEL_DESIGN_TEMPLATE.md)
- [Event Specification](templates/EVENT_SPEC_TEMPLATE.md)
- [Feature Specification](templates/FEATURE_SPEC_TEMPLATE.md)
- [Task Specification](templates/TASK_SPEC_TEMPLATE.md)

## Documentation tree

~~~text
README.md
docs/
├── 00_PROJECT_CHARTER.md
├── 01_GAME_DESIGN.md
├── 02_GAMEPLAY_AND_UX.md
├── 03_EVENT_AND_LEVEL_PROGRESSION.md
├── 04_SAVE_PROFILE_TIMELINE.md
├── 05_TECHNICAL_DIRECTION.md
├── 06_PERFORMANCE_AND_COMPATIBILITY.md
├── 07_PRODUCTION_PLAN.md
├── 08_OPEN_DECISIONS.md
├── 09_LANGUAGE_POLICY.md
├── CHANGELOG.md
├── README.md
├── production/
│   ├── README.md
│   ├── 00_PROJECT_MANAGEMENT.md
│   ├── 01_REQUIREMENTS.md
│   ├── 02_ACCEPTANCE_CRITERIA.md
│   ├── 03_PRODUCT_BACKLOG.md
│   ├── 04_ROADMAP_AND_MILESTONES.md
│   ├── 05_SPRINT_PLAN.md
│   └── 06_RISK_REGISTER.md
├── technical/
│   ├── README.md
│   ├── 01_SYSTEM_ARCHITECTURE.md
│   ├── 02_CODE_CONVENTIONS.md
│   └── 03_TEST_PLAN.md
└── templates/
    ├── LEVEL_DESIGN_TEMPLATE.md
    ├── EVENT_SPEC_TEMPLATE.md
    ├── FEATURE_SPEC_TEMPLATE.md
    └── TASK_SPEC_TEMPLATE.md
~~~
