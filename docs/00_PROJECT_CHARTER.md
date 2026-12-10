# 00 — VACANT Project Charter

**Status:** APPROVED BASELINE  
**Last updated:** 2026-12-10

## 1. Product statement

VACANT is a first-person psychological-horror exploration and puzzle game focused on discovery, reasoning, and unsettling changes within familiar, physically plausible environments.

**Creative principle:** “The world does not break the rules of reality. It simply stops playing by the player's expectations.”

**Positioning line:** “Familiar controls. Unfamiliar experiences.”

VACANT is not intended to compete with AAA games through scale or visual spectacle. It aims to stand out through distinctive but approachable gameplay, clear and intuitive UX, compelling storytelling, and a consistent atmosphere.

## 2. Project goals

- Deliver grounded psychological horror without relying on monsters or combat.
- Make players curious and suspicious, create a strong sense of being trapped, and deliver meaningful relief when they find a way forward.
- Use reusable systems that provide depth without unnecessary complexity.
- Support mainstream PCs and mid-range integrated GPUs without excessive sacrifices to visual quality or gameplay.
- Keep the scope realistic for a solo developer.
- Make the game easy to learn while allowing situations and discoveries to feel unfamiliar.

## 3. Product scope

- **View:** 3D, first-person.
- **Genre:** Psychological horror, exploration and puzzles.
- **Engine:** Godot 4; GDScript.
- **Structure:** Five areas containing connected local stories that contribute to a larger mystery.
- **Target playtime:** Approximately 3–4 hours for a typical campaign playthrough.
- **Platform direction:** Desktop first. Mobile ports may follow later and must not constrain the initial desktop experience unnecessarily.

## 4. Non-goals

The current direction does not include:
- Combat-focused gameplay, weapon systems, or monster-chase gameplay as a core loop.
- Health, stamina, death, conventional Game Over, or punishment through loss of important progress.
- Supernatural entities, portals, teleportation, impossible geometry, non-Euclidean spaces, or literal reality distortion.
- A large open world, crafting, skill trees, economy systems, or a complex inventory.
- Dependence on ray tracing, volumetric fog, screen-space reflections, SDFGI, VoxelGI, or other high-end GPU effects.
- Online accounts, server leaderboards, or cloud saves in the initial release.

## 5. Design pillars

### Pillar 1 — Grounded unease

The environment obeys ordinary physical rules. Unease comes from objects, routes, lighting, locks, documents, sounds, access systems, and procedures behaving differently from what the player expects.

### Pillar 2 — Readable, approachable interaction

Use familiar controls, one primary contextual interaction button, and minimal HUD. Players should focus on the world rather than learning a complicated control scheme.

### Pillar 3 — Discovery over exposition

Tell the story through environments, documents, photographs, recordings, and traces. Do not explain the entire mystery through long exposition.

### Pillar 4 — Trapped, then released

The intended emotional arc is to recognize that progress has become difficult or apparently impossible, feel increasingly trapped, and then experience strong relief after independently discovering the correct way forward.

### Pillar 5 — Lean production, real quality

Reuse systems and assets. Do not add a feature simply because it is technically interesting. Each feature must provide meaningful value to gameplay, UX, accessibility, or the story.

## 6. Production constraints

- Solo-developed project.
- Prototype target: 10–20 minutes.
- Initial prototype capacity estimate: 30–80 hours (2–4 weeks at 15–20 hours per week). This is a planning estimate, not a delivery commitment.
- Initial planning budget: approximately EUR 500–1,500, spent in stages.
- Earlier full-game workload estimate: approximately 900–1,450 hours. This is provisional and must be revised after the Vertical Slice.
- Scope control is a production requirement, not merely a final optimization task.

## 7. Decision governance

Approved Baseline does not mean immutable. A meaningful change should:
1. State the problem or evidence that motivates the change.
2. Assess effects on gameplay, narrative, UX, performance, cost, save compatibility and scope.
3. Be approved by the developer before becoming the new baseline.
4. Be reflected in all affected documents and recorded in CHANGELOG.md.

## 8. Success criteria

VACANT is on the right track when:
- Players understand the controls without a lengthy tutorial.
- Environmental changes make players curious and investigative rather than merely frustrated.
- Puzzles can be reasoned through using evidence available in the game.
- The Main Loop never creates a softlock.
- Low settings preserve all gameplay-critical information.
- The game delivers a memorable atmosphere and story within a scope a solo developer can complete.