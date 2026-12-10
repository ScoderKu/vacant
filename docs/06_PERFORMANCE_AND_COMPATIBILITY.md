# 06 — Performance & Compatibility Direction

**Status:** APPROVED TARGET DIRECTION; numeric targets and renderer require validation.  
**Last updated:** 2026-12-10

## 1. Hardware philosophy

VACANT should be designed for mainstream PCs from roughly the last 7–8 years, including mid-range integrated GPUs. It should not sacrifice core gameplay or too much visual quality solely to support extremely old or weak hardware.

Older machines remain useful for compatibility and stress testing, but they are not the primary design anchor.

## 2. Provisional performance targets

| Target tier | Reference class | Initial target |
|---|---|---|
| Lower-bound iGPU | Intel UHD 620 class | 720p / 30 FPS, Low |
| Recommended iGPU | AMD Radeon 660M class | 1080p / 60 FPS, Low–Medium |
| Older discrete GPU test | GeForce GTX 970 class | 1080p / 60 FPS target, subject to testing |
| High-end reference | GeForce RTX 2070 SUPER | Quality and performance reference |

These are development targets, not published minimum/recommended requirements. Confirm through exported builds and representative scenes.

## 3. Available test hardware

| CPU / Device | GPU | RAM | Testing role |
|---|---|---:|---|
| Intel Core i7-3520M | Intel HD Graphics 4000 | 8 GB single-channel | Old hardware compatibility/stress |
| Intel Celeron N4020 | Intel UHD Graphics 600 | 4 GB | Very-low-end smoke test only; not a target |
| Intel Core i5-8625U | Intel UHD Graphics 620 | 16 GB dual-channel | Lower-bound iGPU reference |
| AMD Ryzen 5 6600H | Radeon 660M | 32 GB dual-channel | Recommended iGPU reference |
| GeForce GT 730 | 1 GB GDDR5 | System-dependent | Legacy discrete GPU compatibility |
| GeForce GTX 970 | Discrete GPU | System-dependent | Older discrete GPU reference |
| Ryzen 7 1700 desktop | RTX 2070 SUPER 8 GB | 32 GB DDR4-2133 | Main development/high-end reference |

The Celeron N4020 system is extremely limited and should not dictate visual or gameplay compromises. The i7-3520M and GT 730 are useful for additional compatibility checks.

## 4. Renderer evaluation

- Compatibility Renderer is the preferred prototype candidate for broad compatibility.
- Mobile Renderer should be benchmarked against Compatibility using the same representative scene.
- Do not finalize the renderer until the benchmark scene has been tested on the available hardware.
- Forward+ is not currently required by the visual direction.

Renderer selection must consider actual feature needs, performance, driver stability and desktop-first deployment—not assumptions based on renderer names alone.

## 5. Visual performance guidelines

- Prefer baked lighting where practical.
- Use simple shaders and reusable materials.
- Most textures should be 512 px–1K; use 2K selectively for important close-up assets.
- Avoid routine use of 4K textures.
- Limit dynamic lights and shadow-casting lights.
- Avoid reliance on ray tracing, volumetric fog, screen-space reflections, SDFGI and VoxelGI.
- Use restrained particles and post-processing.
- Prefer modular geometry and reusable props.
- Low settings must preserve gameplay-critical clues, object readability, necessary lighting and puzzle information.

## 6. CPU, physics and memory guidelines

- Use controlled object handling rather than unrestricted rigid-body simulation for every object.
- Use event-driven state updates instead of polling many objects every frame.
- Reuse scene instances and resources where appropriate.
- Load area content deliberately; avoid keeping the entire world active without a reason.
- Profile shared GPU memory as well as ordinary system RAM on iGPU devices.
- Monitor shader compilation and first-use stutter.

## 7. Installation size

- Initial installation-size target: approximately 3–5 GB.
- Reassess asset compression, duplicated resources and unused content when approaching or exceeding 8 GB.
- Do not damage important audio or visual quality solely to hit a size number.

## 8. Benchmark scene and test protocol

Build one reusable Performance Benchmark Scene/Vertical Slice containing:
- One representative room, one corridor and one side room.
- Player controller and camera.
- Interaction and controlled object handling.
- One puzzle with representative clues.
- One or two environmental changes.
- Ambient and positional audio.
- One Safe Zone and a save/checkpoint test.

Measure:
- Average FPS and 1% lows.
- Frame time and visible stutter.
- CPU/GPU utilization where available.
- System RAM and shared GPU memory.
- Scene and application load times.
- Performance after 10–15 minutes to detect thermal/power throttling.

Use exported game builds, not only the Godot editor. Record resolution, graphics settings, power mode, driver and thermal conditions for each test.

## 9. Validation rule

A target is VALIDATED only after repeatable tests on representative hardware. Until then, all figures in this document remain provisional development targets.