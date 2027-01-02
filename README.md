## Authoritative responsibility boundary

- **PhotoMason-TS creates the still artwork:** character designs, character sheets, backgrounds, props and other static visual assets. VideoMason does not own original character-image generation.
- **RasterMason-TS animates character artwork:** frame-by-frame/key-pose/in-between preparation and frame-level character quality review. VideoMason consumes its ordered transparent frames and timing manifest; it does not duplicate the character-animation engine.
- **HyperAutomation-TS owns the Director:** story intake, story/scene order, approvals, shared scene/timeline contracts and cross-engine orchestration. VideoMason consumes the approved plan and must not implement a competing story Director.
- **VideoMason-TS owns complete video assembly:** scene composition, placing character frames over backgrounds, props and effects, camera/timeline execution, transitions, audio-video muxing, final encoding, mastering and technical media QC.

## FFmpeg / FFprobe ownership

**FFmpeg and FFprobe belong exclusively to VideoMason-TS** for media rendering, caption/subtitle burn-in, compositing, transcoding, audio-video muxing, final encoding, probing and technical QC. HyperAutomation-TS must not install or invoke its own FFmpeg pipeline. It supplies manifests and requirements, then consumes VideoMason's output MP4 and QC report.

The current HyperAutomation-TS implementation still contains a legacy HyperFrames render, FFmpeg caption-burn/final-edit scripts and FFprobe QC. These must be migrated into this repository and exposed through a versioned, reproducible VideoMason interface. The main-repo legacy implementation must remain until the replacement is implemented, tested, and verified end-to-end; do not claim the migration complete merely because README ownership has changed.

## Input and output contract

**Inputs:** approved scene/timeline manifest from HyperAutomation-TS; background/character/prop still assets from PhotoMason-TS; ordered transparent character frames and frame timing/action metadata from RasterMason-TS; synchronized audio tracks from AudioMason-TS, SfxMason-TS and BgmMason-TS.

**Outputs:** final playable MP4, technical QC report (codec, dimensions, frame rate, duration, audio streams, file integrity), and any required intermediate render diagnostics. VideoMason does not invent character identity or replace the source animation frames.

---

# VideoMason-TS


## VideoMason delivery scope — two-part plan

VideoMason-TS is divided into two clearly separated workstreams. **Only the image-based video workstream is Phase 1.** Motion-based character animation is a future project and must not be treated as part of the current Phase 1 commitment.

### 1. Image-based video — Phase 1

Phase 1 focuses on assembling finished videos from supplied still images and other already-prepared assets. It does not require VideoMason to create or rig character motion.

Planned Phase 1 capabilities:

- Accept approved story/scene manifests and supplied still images from PhotoMason-TS or the creator.
- Preserve explicit story image paths and narrative order; never shuffle or silently reorder supplied images.
- Arrange backgrounds, characters, props, overlays and other visual assets into complete scenes.
- Apply scene-aware camera movement to still-image compositions: pan, zoom, push-in, pull-out and static holds, with crop-safe framing.
- Control scene duration, shot timing, transitions and the shared video timeline from approved manifests.
- Support 9:16 and 16:9 aspect ratios, safe areas and configurable output dimensions.
- Add captions/subtitles when requested, with controlled placement and burn-in.
- Synchronize supplied narration, dialogue, BGM and SFX tracks to the scene timeline; audio generation remains owned by the specialist audio engines.
- Use the VideoMason-owned FFmpeg/FFprobe layer for compositing, caption burn-in, audio-video muxing, transcoding, final MP4 encoding, probing and technical QC.
- Produce a playable final MP4, render metadata, diagnostics and a technical QC report.
- Validate image ordering, missing assets, framing/cropping, timing, stream integrity, audio/video synchronization and output-file integrity.

**Phase 1 boundary:** movement of a complete still image or scene through camera transforms is image-based video. It is not character animation. A flattened character image must not be represented as walking, gesturing or performing articulated actions.

### 2. Motion-based video — Future project

Motion-based video is a separate future project. It covers actual character movement and the advanced animation systems required to make characters perform actions rather than merely move as a complete image.

The future project includes:

- Character and object understanding, semantic body-part segmentation and image preparation.
- Occlusion analysis and reconstruction of hidden body regions.
- Automatic 2D skeleton generation, rigging, skinning, deformation and joint constraints.
- Character actions such as walking, running, turning, reaching, grasping, lifting, swinging, falling, sitting, standing and gesturing.
- Facial expressions, gaze, blinking, head movement and full-body emotional posture.
- Keyframe, motion-curve, timing, easing, anticipation, follow-through and action-transition systems.
- Character/prop attachment, release, object interaction, physics, collision and environment response.
- Dynamic lighting, shadows, material response and scene-aware visual effects.
- Motion continuity, character identity preservation and Director-timeline integration.
- Motion-specific diagnostics and visual acceptance proofs.

All existing character-animation vision, rigging and motion architecture, research references, motion capability extraction, character-preparation/rigging/motion roadmap, physics and lighting plans, and motion-specific acceptance criteria are retained below as future-project design material. They are not Phase 1 deliverables.

---

**The final video assembly, editing, compositing and media-rendering engine in the TasavvurSmith pipeline.**

VideoMason-TS receives static visual assets from PhotoMason-TS and ordered character-animation frames from RasterMason-TS. It assembles complete scenes and finished videos using Director-approved manifests from HyperAutomation-TS. It builds original, replaceable editing/compositing/rendering components informed by open-source research rather than becoming a thin wrapper around one existing repository.

> **Current status:** Planning / architecture definition. No animation capability is considered implemented until it is present in this repository and passes a reproducible test.

## Future project: Motion-based video — vision

Given a reference image and a sequence of story actions, VideoMason-TS should be able to:

1. identify the character and relevant scene objects;
2. prepare the character image for animation;
3. create or infer a usable skeleton and rig;
4. generate controlled character actions;
5. coordinate hands, props, collisions, and environmental effects;
6. preserve character identity and visual continuity across shots; and
7. render and validate a final video.

For the future motion-based project, the initial technical target is **2D, reference-image-driven character animation**. A hybrid approach may use deterministic rig-based animation for controllable actions and AI image/video generation for tasks that benefit from learned visual synthesis. A future 3D path is a separate extension, not a prerequisite for the first milestone.

## Product principles

- **Character motion, not slideshow motion:** camera pans, zooms, and transitions do not count as character animation.
- **Reference fidelity:** preserve the character's identity, proportions, clothing, accessories, and selected art direction.
- **Action control:** actions must be describable, timed, repeatable, and inspectable.
- **Story-aware orchestration:** actions, props, environment, camera, and audio must follow a shared scene timeline.
- **Modular architecture:** each subsystem has a clear interface and can be replaced independently.
- **Local-first research:** prefer reproducible open-source components and avoid mandatory paid generation APIs.
- **Honest status:** distinguish implemented, prototype, research candidate, blocked, and not started.
- **License compliance:** review the license, model weights, training/data terms, and attribution requirements before adopting any code, model, or asset.

## Planned architecture

### 1. Input and scene understanding

- Accept reference images, optional additional views, story beats, action descriptions, and scene assets.
- Detect characters, props, and relevant regions.
- Convert the story into structured scenes, shots, actors, props, and timed actions.
- Preserve user-supplied story text and dialogue exactly when passed through the pipeline.

**Outputs:** scene specification, entity inventory, action plan, and reference-asset manifest.

### 2. Character intelligence and image preparation

- Character and object detection.
- Foreground/background separation and instance segmentation.
- Semantic body-part segmentation: head, torso, upper/lower arms, hands, upper/lower legs, feet, hair, clothing, and accessories.
- Occlusion analysis: identify hidden or overlapping body parts.
- Image inpainting/reconstruction for areas exposed when limbs move.
- Pose and keypoint estimation, with confidence values.
- Quality checks for missing limbs, merged parts, mask leakage, and inconsistent anatomy.

**Important:** generic object segmentation alone is not sufficient. The engine needs semantic part labels and a reconstruction strategy before it can reliably rig arbitrary character references.

**Outputs:** layered character asset, masks, part metadata, pose landmarks, and preparation report.

### 3. Rigging and deformation

- Generate a 2D skeleton with configurable joints and pivot points.
- Support hierarchical bones, parent-child transforms, and neutral/rest poses.
- Bind image layers or meshes to bones using weights.
- Support forward kinematics (FK) and inverse kinematics (IK).
- Handle mesh deformation, bend limits, joint constraints, and corrective adjustments.
- Provide manual correction hooks when automatic rigging confidence is low.
- Save a reusable rig per character so it can be reused across scenes.

**Outputs:** rig definition, skinning weights, joint constraints, and rig validation report.

### 4. Motion and action generation

- Build a reusable action library: idle, walk, run, turn, reach, grasp, lift, swing, release, fall, sit, stand, react, and gesture.
- Generate motion from keyframes, motion curves, pose sequences, and procedural rules.
- Support timing, easing, anticipation, follow-through, overlap, and secondary motion.
- Retarget compatible motion onto different character rigs.
- Blend actions and transition between states without abrupt pose changes.
- Support facial expressions, eye direction, blinking, head movement, and full-body emotional posture.
- Keep generated motion editable and deterministic where practical.

**Outputs:** timed motion clips, pose tracks, state transitions, and motion diagnostics.

### 5. Object interaction and physics

- Attach and release props through hand/prop constraints.
- Support grip points, contact points, and interaction events.
- Simulate gravity, collision, momentum, and constrained movement where useful.
- Coordinate character animation with prop motion: a hand must follow a held object, and a released object must continue independently.
- Add environment responses such as impact, water ripples, dust, leaves, and simple secondary motion.
- Use physics selectively; authored animation remains available when simulation would be unstable or visually undesirable.

**Outputs:** interaction constraints, physics events, object tracks, and collision diagnostics.

### 6. Scene, camera, and continuity direction

- Convert story beats into shot plans and timed scene events.
- Coordinate character actions, props, environment, camera, and transitions on one timeline.
- Preserve screen direction, character scale, position, and visual identity between shots.
- Support 9:16 and 16:9 framing and configurable safe areas.
- Keep camera movement separate from character movement in both implementation and quality reports.

**Outputs:** scene timeline, shot plan, continuity metadata, and camera tracks.

### 7. Audio synchronization

- Provide timed audio tracks and event markers for narration, dialogue, music, and sound effects.
- Synchronize actions and reactions with audio cues.
- Keep audio optional and independent from the core animation renderer.
- Do not generate subtitles unless explicitly requested by the creator.

**Outputs:** audio timeline and synchronization report.

### 8. Rendering, compositing, and quality control

- Render animation frames from the scene timeline.
- Composite character layers, props, backgrounds, lighting, shadows, and effects.
- Encode final MP4 with configurable resolution, aspect ratio, frame rate, and quality.
- Detect flicker, broken anatomy, missing layers, frame jumps, clipping, visual discontinuity, and audio sync errors.
- Store intermediate diagnostics and a final render report.
- Require a real rendered proof before declaring a capability complete.

**Outputs:** preview, final MP4, render metadata, and QC report.

## Research references

These are research candidates, not approved dependencies or claims of integration. Inspect current repository state, implementation quality, supported formats, model requirements, license, and reproducibility before selecting any component.

| Area | Candidate | Intended study |
|---|---|---|
| Segmentation | [facebookresearch/sam2](https://github.com/facebookresearch/sam2) | Object/region masks and video mask propagation; semantic body-part labeling still needs additional work. |
| Pose estimation | [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) | Body, hand, face, and whole-body keypoints. |
| 2D skeletal animation | [thomasdullien/boneyard](https://github.com/thomasdullien/boneyard) | Reference-drawing rigging, mesh deformation, and 2D animation concepts. |
| Rigging/editor concepts | [skeletal-animation/editor](https://github.com/skeletal-animation/editor) | Bones, weighted meshes, IK, constraints, and timeline patterns; verify repository identity and maintenance before adoption. |
| Rigging/editor concepts | [jaisurya-dev-art/rigby2d](https://github.com/jaisurya-dev-art/rigby2d) | Auto-rigging, mesh animation, IK, and rendering workflow; verify maturity and license. |
| AI motion research | [HumanAIGC/AnimateAnyone](https://github.com/HumanAIGC/AnimateAnyone) | Reference-conditioned character animation and identity preservation. |
| Pose capture | [KitsuMate/MediaToPose](https://github.com/KitsuMate/MediaToPose) | Extracting body/hand/face pose signals and applying them to rigs; verify current status. |
| Physics | [pmndrs/react-three-rapier](https://github.com/pmndrs/react-three-rapier) | Rigid bodies, joints, collision, and physics if/when a compatible 3D runtime is selected. |

No candidate is mandatory. Prefer the smallest set of components that passes our own tests. Do not copy code without reviewing its exact license and dependency obligations. Research notes must distinguish source-code licenses from model-weight and dataset terms.

## External repository research — 21-repository review

The following repositories were reviewed as potential sources of algorithms, implementation patterns, production workflows, and visual references. **A research mention is not an integration, dependency approval, or endorsement.** Before adopting anything, inspect the exact source, current maintenance state, runtime/dependency requirements, license, model weights, datasets, and attribution obligations; then build a small proof against VideoMason-TS acceptance tests.

### Strong candidates for focused technical study

| Repository | Potential contribution | Boundary / caution |
|---|---|---|
| [JDhruv14/line-art-animation](https://github.com/JDhruv14/line-art-animation) | Procedural gait, walk/run motion, springs, pendulums, wind, and secondary motion. | Useful motion techniques; not automatic character segmentation or full rig generation. |
| [alchaincyf/huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Art-style system, animation grammars, parameterized clips, and code-generated visual storytelling. | Study as a style/grammar reference; validate its implementation and licensing independently. |
| [alexgreensh/anidoodle](https://github.com/alexgreensh/anidoodle) | Procedural illustration, deterministic creative coding, 2D/3D animation, and motion graphics. | Useful for reproducible procedural visuals; not a substitute for semantic character preparation. |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Frame-based composition, sequencing, timeline control, audio/video synchronization, and rendering. | Evaluate as a rendering/composition option. Review its current license and commercial-use requirements before adoption. |
| [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) | TypeScript animation timelines, generator-driven motion, vector graphics, preview, and voice-over synchronization. | Candidate for timeline/vector animation patterns; compare runtime and rendering trade-offs. |
| [juliangarnier/anime](https://github.com/juliangarnier/anime) | Keyframes, easing, SVG/object animation, stagger, callbacks, and timelines. | A motion interpolation tool, not a character segmentation or skeletal-rigging solution. |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Cinematic direction and motion-design workflow, artwork animation, music editing, and export QA. | Treat as workflow/skill reference; verify tool assumptions and licensing. |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Film-style prompt references and code-generated film examples. | Style inspiration/reference; not a core animation runtime. |
| [Vincentwei1021/mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) | Motion-design style examples with prompts and source projects. | Reusable visual-design references only after checking each asset/source license. |
| [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | Composition, layout, visual asset, infographic, and design-system guidance. | Supports scene composition and art direction, not character rigging. |
| [OpenMontage-desktop/OpenMontage](https://github.com/OpenMontage-desktop/OpenMontage) | Agentic production orchestration, scene workflows, animation skills, editing, and QA patterns. | Study modular workflow and QA practices; do not import its entire stack by default. |
| [gongnyang/reelforge](https://github.com/gongnyang/reelforge) | Modular agent-native video pipeline, deterministic HTML rendering, and editable scenes. | One of multiple projects named ReelForge; confirm this is the intended repository before deeper adoption. |
| [fahmid-juboraj/reelforge](https://github.com/fahmid-juboraj/reelforge) | GPU motion graphics, shaders, kinetic typography, and beat-synchronized visuals. | Separate ReelForge project; assess independently from the repository above. |
| [danielgatis/rembg](https://github.com/danielgatis/rembg) | Foreground extraction, alpha mattes, and transparent-image preparation. | Background removal is not semantic body-part segmentation. |
| HyperAutomation shared sound-design contract | Director-approved SFX event IDs and scene-time markers supplied to SfxMason-TS. | VideoMason emits action/physics evidence only; SFX generation and Earshot research ownership sit outside VideoMason. |

### Specialized, lower-priority, or unresolved entries

| User-provided name | Identified repository / status | Assessment |
|---|---|---|
| Tegaki | [gkurt/tegaki](https://github.com/gkurt/tegaki) | Stroke-by-stroke handwriting animation. Useful not only for handwritten titles but also for scenes where a character writes on paper, a board, a wall, or another surface: reveal strokes in writing order and synchronize them with the hand/pen action. Requires a separate character-hand rig, pen grip, contact tracking, and surface alignment; Tegaki handles the writing strokes, not the character's arm animation. |
| Design-engineering | [AgentsORG/design-engineering](https://github.com/AgentsORG/design-engineering) | UI/design engineering skills and evaluation; low priority for the animation engine itself. |
| Shotcraft | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Shot recipes and Remotion-oriented video creation skill; potentially useful for shot planning, not the character rig core. |
| Plugins | Exact repository not uniquely identified from the name alone. | Do not select or integrate until the exact URL is supplied. |
| Motions | Exact repository not uniquely identified from the name alone. | Do not select or integrate until the exact URL is supplied. |
| Motion-repo | Exact repository not uniquely identified from the name alone. | Do not select or integrate until the exact URL is supplied. |
| Personalive | Exact repository not uniquely identified from the name alone. | Do not select or integrate until the exact URL is supplied. |

### Capability extraction map

The review suggests the following **VideoMason-owned components to design and test**, rather than cloning whole repositories:

1. Procedural gait solver — informed by Line Art Animation.
2. Spring and secondary-motion system — informed by Line Art Animation.
3. Art-style engine and animation-grammar engine — informed by Huashu Art Motion.
4. Procedural illustration engine — informed by Anidoodle.
5. Character motion timeline — informed by Motion Canvas.
6. Keyframe and easing engine — informed by Anime.js.
7. Frame-based renderer and scene compositor — informed by Remotion and ReelForge.
8. Cinematic direction and shot-planning workflow — informed by Cinetic Studio and Shotcraft.
9. Film-style and motion-graphics preset libraries — informed by Lemo Opuscar and MG Styles 15.
10. Visual composition rules — informed by Huashu Design.
11. Production orchestrator and animation QA workflow — informed by OpenMontage and ReelForge.
12. Handwriting/stroke animation adapter — informed by Tegaki, synchronized with pen/hand motion and the target writing surface.
13. Background/alpha extraction adapter — informed by rembg.
14. Action/physics-to-sound event markers — provide validated scene-time evidence to the HyperAutomation Director; SfxMason-TS owns Foley and SFX production.

These are candidate capabilities, not completed features. They must use stable internal interfaces so that a reference project can be replaced without rewriting the engine.

### Critical technical gap confirmed by the review

The reviewed list does **not** provide a complete, proven solution for turning an arbitrary single character image into animation-ready semantic layers. The most difficult unresolved chain remains:

- semantic separation of head, torso, upper/lower limbs, hands, feet, hair, clothing, and accessories;
- reconstruction of body regions hidden behind other parts;
- reliable neutral-pose and joint/pivot estimation;
- automatic rig creation, skinning, and deformation validation.

SAM2-style region masks and rembg-style foreground extraction are useful building blocks, but neither alone solves semantic limb separation and hidden-part reconstruction. This gap remains a first-class requirement in the future motion-based project's character-preparation and rigging phases; it must not be hidden behind camera motion or image-to-video claims.

## Motion-based future-project delivery roadmap

### Future motion phase 0 — Requirements and technical design
- [ ] Freeze the first target: 2D reference-image-driven animation.
- [ ] Define supported input formats and the scene/action schema.
- [ ] Define interfaces between preparation, rigging, motion, interaction, timeline, and renderer.
- [ ] Establish a license/model audit template.
- [ ] Define measurable proof scenes and quality gates.

### Future motion phase 1 — Character preparation
- [ ] Build character/prop detection.
- [ ] Produce semantic body-part masks from a single reference image.
- [ ] Reconstruct occluded regions needed for movement.
- [ ] Estimate pose landmarks and confidence.
- [ ] Export a layered character package.
- [ ] Validate on multiple character designs and poses.

### Future motion phase 2 — Automatic 2D rigging
- [ ] Generate a skeleton and joint pivots from prepared layers and landmarks.
- [ ] Bind layers/mesh to the skeleton.
- [ ] Implement FK, IK, joint limits, and deformation.
- [ ] Add a correction path for low-confidence automatic rigs.
- [ ] Export and reload a reusable character rig.

### Future motion phase 3 — Actual character motion
- [ ] Implement idle, walk, turn, reach, grasp, lift, swing, release, fall, sit, and stand.
- [ ] Implement transitions, timing curves, anticipation, and follow-through.
- [ ] Add facial and body expressions.
- [ ] Retarget selected motions to a second character.
- [ ] Produce a 5–10 second proof in which the character itself visibly performs multiple actions.

### Future motion phase 4 — Props, physics, and environment
- [ ] Implement hand/prop attachment and release.
- [ ] Add gravity, collision, and selected joint constraints.
- [ ] Synchronize character motion with prop motion.
- [ ] Add simple environment reactions.
- [ ] Validate interactions under different timings and poses.

### Future motion phase 5 — Director timeline and continuity
- [ ] Convert story beats into structured action tracks.
- [ ] Coordinate characters, props, environment, camera, and transitions.
- [ ] Validate shot-to-shot character and scene continuity.
- [ ] Add optional audio event synchronization.

### Future motion phase 6 — Rendering and production validation
- [ ] Render deterministic previews and final MP4 files.
- [ ] Add visual and audio QC.
- [ ] Run an end-to-end reference-image-to-MP4 test.
- [ ] Document runtime requirements, limitations, and reproducible commands.

## Proof and acceptance criteria

The project must not be called a working character animation engine until all applicable criteria below pass:

1. **Preparation proof:** a reference image is separated into usable semantic body parts, with occluded regions handled well enough for the target motion.
2. **Rig proof:** an automatically generated rig can move the head, torso, arms, hands, and legs without obvious layer separation or broken joints.
3. **Motion proof:** a character visibly walks, reaches, grasps, performs an action, reacts, and changes posture. Camera-only motion does not count.
4. **Interaction proof:** a prop can be held, moved, released, and affected by gravity/collision while remaining visually connected to the action.
5. **Continuity proof:** the character remains recognizably consistent across multiple shots.
6. **Render proof:** a playable MP4 is produced and accompanied by a QC report.
7. **Reproducibility:** the proof can be regenerated from documented inputs and commands.

The initial showcase should use a simple original test scene, followed by a story-driven scene such as a woodcutter handling and dropping an axe. Test scenes should not include subtitles unless explicitly requested.

## Non-goals for Phase 1 — Image-based video

- Building a general-purpose video editor or dashboard.
- Replacing the main story-orchestration project.
- Requiring a paid cloud video-generation API.
- Treating pan/zoom, transitions, or animated captions as character animation.
- Building a full 3D character pipeline before the 2D workflow is proven.
- Integrating every research repository or framework listed above.

## Progress tracking

Implementation status must be updated in this README as work proceeds. Mark a task complete only when its code, tests, and relevant proof exist in this repository. Keep research candidates separate from selected dependencies, and record blockers and corrections explicitly.

**Definition of success:** a user supplies a character reference and story actions; VideoMason-TS prepares the character, creates a usable rig, animates meaningful actions and interactions, and produces a coherent, validated MP4.


## Physics and lighting systems — planned VideoMason integration

**Ownership boundary:** HyperAutomation-TS owns the Director and shared scene/timeline orchestration. VideoMason-TS consumes the Director's scene events and supplies animation-engine-specific character/prop rigs, geometry, material bindings, physics adapters, lighting adapters, and compositing. VideoMason must not implement a competing story Director.

### Physics capability plan

VideoMason requires a reusable physics adapter for physically plausible object and character-environment interaction, while retaining authored animation control.

**Candidate repositories for technical study (not approved dependencies):**

| Candidate | Repository | Capability to evaluate |
|---|---|---|
| Box2D | [erincatto/box2d](https://github.com/erincatto/box2d) | Rigid bodies, gravity, collision, joints, contact response, friction, restitution. |
| Matter.js | [liabru/matter-js](https://github.com/liabru/matter-js) | JavaScript 2D bodies, constraints, collision detection, and events. |
| Planck.js | [piqnt/planck.js](https://github.com/piqnt/planck.js) | JavaScript Box2D-style 2D simulation. |
| Rapier | [dimforge/rapier](https://github.com/dimforge/rapier) | WASM/Rust-backed 2D/3D rigid-body and collision capability. |
| Chipmunk2D | [slembcke/Chipmunk2D](https://github.com/slembcke/Chipmunk2D) | Rigid-body collision and constraint solver patterns. |
| Verlet.js | [subprotocol/verlet-js](https://github.com/subprotocol/verlet-js) | Soft constraints, rope/cloth-style motion, and secondary dynamics. |
| GPU Gems 2D Fluid | [Scrawk/GPU-GEMS-2D-Fluid-Simulation](https://github.com/Scrawk/GPU-GEMS-2D-Fluid-Simulation) | Fluid simulation concepts for ripples, waves, and splashes. |
| 2D Fluid Sim | [candycat1992/2DFluidSim](https://github.com/candycat1992/2DFluidSim) | Fluid solver and visualization techniques. |

**Components to design:**

1. Rigid-body dynamics: mass, gravity, acceleration, velocity, momentum, impulse, damping, friction, restitution, and fixed-step integration.
2. Collision/contact: broad and narrow phase, contact points, collision response, penetration correction, surface contact, triggers, and collision events.
3. Constraints and attachments: joints, springs, ropes, distance constraints, grip anchors, hand/prop attachment, and release.
4. Character dynamics: push, pull, lift, balance, loss of balance, fall, landing, foot contact, and recovery cues.
5. Prop dynamics: drop, throw, bounce, roll, slide, swing, break, and object-to-object collision.
6. Soft/secondary motion: cloth, hair, rope, chain, spring response, and follow-through.
7. Environment response: water ripple, splash, droplets, dust, debris, leaves, and impact-triggered effects.
8. Determinism and diagnostics: stable simulation steps, seeded procedural effects, replayable snapshots, event logs, and collision reports.

**Boundary:** physics must not replace character animation or automatic rigging. The rig/motion system authors poses and action intent; physics resolves forces, contacts, prop trajectories, and selected secondary responses. Artistic overrides are required when physically exact motion harms readability or style.

### Lighting capability plan

Lighting must be scene-aware and time-dependent, not a static brightness overlay. It must support stylized 2D rendering first, with optional 2.5D depth and occlusion data.

**Candidate repositories for technical study (not approved dependencies):**

| Candidate | Repository | Capability to evaluate |
|---|---|---|
| Pixi lights and shadows | [dobrado76/pixi-lights-and-shadows](https://github.com/dobrado76/pixi-lights-and-shadows) | Dynamic 2D light and shadow patterns. |
| Godot 2D Global Illumination | [samuelbigos/godot_2d_global_illumination](https://github.com/samuelbigos/godot_2d_global_illumination) | Ambient/indirect lighting approximation. |
| SDF 2D Lighting | [greycheeked/SDF-2D-Lighting](https://github.com/greycheeked/SDF-2D-Lighting) | Distance-field light visibility and shadow techniques. |
| SFML 2D Raycasting Lighting | [DevBoii/sfml-2d-raycasting-lighting](https://github.com/DevBoii/sfml-2d-raycasting-lighting) | Raycast-based occlusion and shadows. |
| Godot Better Lighting 2D | [Oman395/godot-better-lighting-2d](https://github.com/Oman395/godot-better-lighting-2d) | 2D light/shadow rendering patterns. |

**Components to design:**

1. Light source registry: directional, point, spot/cone, area approximation, emissive, sunlight, moonlight, fire, bulb, and vehicle headlights.
2. Light transform and animation: world position, orientation, colour, intensity, range, beam angle, softness, attenuation, and timeline tracks.
3. Scene geometry and occlusion: receiver surfaces, depth/order, blockers, visibility, and light-source-to-surface relationships.
4. Illumination: diffuse response, local highlights, falloff, ambient fill, colour temperature, and exposure.
5. Shadow system: cast shadows, hard/soft shadow approximation, contact shadows, moving shadows, and temporal stability.
6. Material response: skin, cloth, hair, metal, glass, water, normal-map response, and emissive surfaces.
7. Environment and cinematic effects: time-of-day lighting, indirect-light approximation, bloom/glow, light beams, and atmospheric effects.
8. Rendering integration: per-layer light passes, masks, compositing order, shader fallbacks, and visual QC.

### Required proof: moving car headlights at evening

A character stands on a sidewalk while a car travels left-to-right with headlights enabled. The Director supplies the car path, speed, character placement/orientation, scene timing, and headlight activation. VideoMason must:
- attach headlight sources to the moving vehicle transform;
- update beam position and direction throughout the shot;
- account for beam spread, distance attenuation, character-facing direction, and scene occlusion;
- animate illumination across the character's face/body and nearby sidewalk;
- update cast/contact shadows as the vehicle passes;
- fade illumination naturally after the car moves away;
- preserve temporal coherence without flicker, popping, or detached light sources.

**Acceptance:** a rendered moving-light proof must show a spatially coherent light sweep and shadow response across multiple frames. A static glow pasted over the character does not pass.

### Shared Director integration contract

- Consume stable scene/entity IDs, transforms, depth/order, dimensions or collision proxies, attachment relationships, materials, timed action beats, interaction events, and camera/timeline data from HyperAutomation-TS.
- Return physics state tracks, light/shadow tracks, timed events, and diagnostics using stable IDs and scene-local timestamps.
- Keep physics and lighting in the same time base as character motion, props, camera, and compositing.
- Preserve authored story order, dialogue, and approved character identity.
- Make the physics backend and lighting renderer replaceable behind internal adapters.
- 2D output is the first target; 2.5D spatial calculations are allowed where they materially improve depth, occlusion, shadows, and light direction. A full 3D renderer is not a prerequisite.

### Implementation checklist

- [ ] Audit candidates, source licenses, dependencies, maintenance, runtime requirements, and compatibility.
- [ ] Select a minimal physics backend and define the VideoMason adapter.
- [ ] Implement rigid-body, collision, contact, constraints, and deterministic stepping.
- [ ] Connect character/prop interaction events to physics.
- [ ] Implement ripple/splash and selected environment-response effects.
- [ ] Select a lighting approach and define renderer-neutral light-source/material schemas.
- [ ] Implement moving light sources, occlusion, illumination, and dynamic shadows.
- [ ] Implement material response and optional normal-map support.
- [ ] Integrate physics and lighting tracks with the HyperAutomation-TS Director timeline.
- [ ] Render the moving-headlight proof and physics interaction proofs.
- [ ] Add deterministic tests, visual regression checks, and render QC.
- [ ] Record selected dependencies and versioned integration details in both repositories.

**Status:** architecture plan only. No new physics or lighting engine is claimed implemented or dependency-approved by this documentation.


## SFX event handoff — HyperAutomation shared capability

VideoMason-TS does not own a procedural Foley or SFX subsystem. The shared [Earshot](https://github.com/Leonxlnx/earshot) research candidate is tracked by HyperAutomation-TS because both animation events and SfxMason-TS may benefit from its procedural sound-design ideas. It must not be duplicated or integrated as a VideoMason runtime dependency.

### VideoMason responsibilities

- Emit stable, scene-local action/physics markers when supported by authored animation or simulation evidence (for example foot contact, landing, prop collision, door movement, or water interaction).
- Include the event ID, actor/prop IDs, scene timestamp, duration or contact window, and relevant surface/material or impact metadata.
- Keep markers deterministic and aligned to the same time base as character motion, props, camera, lighting, and compositing.
- Distinguish observed/validated events from inferred suggestions. Do not generate, source, or automatically approve sound.
- Return event evidence to the HyperAutomation Director. The Director decides whether an SFX event is approved and routes it to SfxMason-TS.

**Boundary:** VideoMason supplies animation and physics evidence; HyperAutomation owns the shared event contract and approval; SfxMason owns SFX generation/sourcing and audio QC. AudioMason owns final mixing. This keeps Earshot research and sound production in one shared audio domain instead of duplicating it across engines.
