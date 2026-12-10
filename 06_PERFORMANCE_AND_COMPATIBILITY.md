# 06 — Performance & Compatibility Targets

**Status:** APPROVED target direction; all numbers are PROVISIONAL until benchmarked.  
**Last updated:** 2026-12-10

## 1. Hardware philosophy

VACANT is **iGPU-first for mainstream PCs**, but does not sacrifice too much visual quality or gameplay to support extremely old/weak computers.

Target is playable, stable experience on mainstream mid-range PCs from roughly the last 7–8 years, particularly decent integrated GPUs. Very old hardware remains useful for compatibility/stress testing, not as the primary design anchor.

## 2. Provisional target tiers

| Tier | Reference class | Initial target |
|---|---|---|
| Lower-bound iGPU | Intel UHD 620 class or equivalent | 720p / 30 FPS, Low |
| Recommended iGPU | Radeon 660M class or equivalent | 1080p / 60 FPS, Low–Medium |
| Older discrete GPU test | GTX 970 class | 1080p performance and compatibility test |
| High reference | RTX 2070 SUPER system | Higher visual quality / reference performance |
| Legacy stress | HD Graphics 4000, GT 730 | Compatibility and bottleneck investigation only |
| Very weak smoke test | UHD 600, 4 GB RAM | Launch/load smoke test only; not a required target |

Targets are planning goals, not published minimum/recommended requirements.

## 3. Developer's available test hardware

| Device | CPU / GPU | RAM | Role |
|---|---|---:|---|
| Laptop A | Intel Core i7-3520M / HD Graphics 4000 | 8 GB single-channel | Legacy CPU/iGPU stress test |
| Laptop B | Celeron N4020 / UHD Graphics 600 | 4 GB | Very-low-end smoke test only; not a primary target |
| Laptop C | Intel Core i5-8625U / UHD 620 | 16 GB dual-channel | Lower-bound iGPU test |
| Laptop D | Ryzen 5 6600H / Radeon 660M | 32 GB dual-channel | Recommended iGPU target test |
| Desktop GPU A | GeForce GT 730, 1 GB GDDR5 | System-dependent | Legacy GPU compatibility test |
| Desktop GPU B | GeForce GTX 970 | System-dependent | Older discrete-GPU test |
| Main development PC | Ryzen 7 1700 / RTX 2070 SUPER 8 GB | 32 GB DDR4-2133 | Development and high-reference test |

Record exact driver versions, power mode, resolution and memory configuration during benchmark runs. Laptop performance can vary with thermal and power limits.

## 4. Renderer strategy

- Godot Compatibility Renderer is the preferred prototype candidate for broad compatibility.
- Godot Mobile Renderer remains a candidate and must be compared in a representative benchmark scene.
- Renderer is NOT finalized until test results show the best balance of iGPU performance, visual quality, feature support and target-platform needs.
- Forward+ is not currently a target requirement.

## 5. Graphics budget

Preferred direction:
- Baked/static lighting wherever practical.
- Restrained dynamic lights and shadows.
- Simple reusable materials and shaders.
- Mostly 512px–1K textures, selective 2K when visible detail justifies it.
- Modular assets and carefully reused geometry/materials.
- Restrained particles and post-processing.
- Avoid relying on ray tracing, volumetric fog, SSR, SDFGI, VoxelGI or expensive screen-space effects.

Low settings must preserve gameplay information: important lights, object readability, puzzle clues and event cues cannot disappear merely because a setting is Low. Quality settings may reduce peripheral fidelity, shadow resolution/distance, texture quality, or optional effects, not core clues.

## 6. Storage target

- Installation target: approximately 3–5 GB.
- If approaching or exceeding 8 GB, review textures, audio, duplicate assets, unused resources and build packaging.
- This is a soft production target, not a hard limit.
- Compress audio appropriately without damaging the audio design pillar.

## 7. Benchmark scene

Build a reusable benchmark/vertical-slice scene containing:
- One main room, one corridor, one side room.
- First-person controller and camera.
- Contextual interaction.
- One controlled held object with inspection and placement.
- One representative puzzle.
- 2–4 clues.
- One or two environment changes.
- Representative ambience, positional audio and interaction sounds.
- One Safe Zone and one checkpoint/save test.

Compare Compatibility and Mobile using the same content and settings.

## 8. Measurements

Record:
- Average FPS.
- 1% low FPS (or equivalent frame-time percentile).
- Frame time and visible stutter.
- CPU and GPU load where measurable.
- RAM usage and GPU/shared memory usage.
- Scene/load transition times.
- Stability after 10–15 minutes.
- Thermal/power throttling on laptops.

Test exported builds, not only the Godot editor. Use the same scene, resolution, graphics settings and test route for comparisons.

## 9. Acceptance principle

Do not compromise core gameplay or essential atmosphere to gain compatibility with hardware far below the target tier. First optimize avoidable costs and asset choices; only then consider visual trade-offs. Any important visual reduction requires a check that it does not remove a clue or alter puzzle readability.
