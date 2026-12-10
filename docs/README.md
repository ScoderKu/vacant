# VACANT Documentation Index

**Documentation baseline:** v1.2  
**Last updated:** 2026-12-10  
**Project stage:** Design / Pre-production

## Reading order

1. Read the Project Charter for the product vision and constraints.
2. Read the Game Design and Gameplay & UX documents for the intended player experience.
3. Read Event & Level Progression and Save, Profile & Timeline for campaign progression and persistence rules.
4. Read Technical Direction, Performance & Compatibility, and Production Plan before building the prototype.
5. Use Open Decisions to track unresolved design questions and implementation risks.
6. Use the templates when authoring individual levels, events, or features.

## Decision status conventions

- **APPROVED BASELINE** — Explicitly approved and used as the current project direction. It may be revised when evidence or production needs justify a change.
- **PROPOSED** — A suggested design or technical approach that has not been approved as a final decision.
- **OPEN** — Not yet decided. Do not treat assumptions as requirements.
- **VALIDATED** — Tested through a prototype, playtest, or measured performance result. Documentation alone does not make a decision validated.
- **DEFERRED** — Intentionally postponed to a later stage.

## Source of truth and change management

- These documents summarize the decisions approved as of the date shown in each document.
- When a decision changes, update every affected document and record the reason in CHANGELOG.md.
- If documents conflict, the latest explicit developer-approved decision takes precedence. Update conflicting documents afterward.
- Detailed **Behavioral Loop** rules and formal **Puzzle Rules** remain OPEN. The documents record only agreed high-level constraints and must not invent missing rules.
- The exact Main Location threshold at precisely 50% Mandatory completion remains OPEN.
- All repository documentation and player-facing game content are authored in English. See the Language Policy.

## Documentation tree

~~~text
README.md
docs/
├── README.md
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
└── templates/
    ├── LEVEL_DESIGN_TEMPLATE.md
    ├── EVENT_SPEC_TEMPLATE.md
    └── FEATURE_SPEC_TEMPLATE.md
~~~