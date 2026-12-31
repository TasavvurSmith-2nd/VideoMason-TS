# VideoMason-TS

**A modular, reference-driven character animation and video generation engine.**

VideoMason-TS is planned as an independent engine that turns a character reference image, scene description, and action plan into coherent animated scenes and a rendered video. The project will build original, replaceable components informed by open-source research rather than becoming a thin wrapper around one existing repository.

> **Current status:** Planning / architecture definition. No animation capability is considered implemented until it is present in this repository and passes a reproducible test.

## Vision

Given a reference image and a sequence of story actions, VideoMason-TS should be able to:

1. identify the character and relevant scene objects;
2. prepare the character image for animation;
3. create or infer a usable skeleton and rig;
4. generate controlled character actions;
5. coordinate hands, props, collisions, and environmental effects;
6. preserve character identity and visual continuity across shots; and
7. render and validate a final video.

The first implementation target is **2D, reference-image-driven character animation**. A hybrid approach may use deterministic rig-based animation for controllable actions and AI image/video generation for tasks that benefit from learned visual synthesis. A future 3D path is a separate extension, not a prerequisite for the first milestone.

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

## Delivery roadmap

### Phase 0 — Requirements and technical design
- [ ] Freeze the first target: 2D reference-image-driven animation.
- [ ] Define supported input formats and the scene/action schema.
- [ ] Define interfaces between preparation, rigging, motion, interaction, timeline, and renderer.
- [ ] Establish a license/model audit template.
- [ ] Define measurable proof scenes and quality gates.

### Phase 1 — Character preparation
- [ ] Build character/prop detection.
- [ ] Produce semantic body-part masks from a single reference image.
- [ ] Reconstruct occluded regions needed for movement.
- [ ] Estimate pose landmarks and confidence.
- [ ] Export a layered character package.
- [ ] Validate on multiple character designs and poses.

### Phase 2 — Automatic 2D rigging
- [ ] Generate a skeleton and joint pivots from prepared layers and landmarks.
- [ ] Bind layers/mesh to the skeleton.
- [ ] Implement FK, IK, joint limits, and deformation.
- [ ] Add a correction path for low-confidence automatic rigs.
- [ ] Export and reload a reusable character rig.

### Phase 3 — Actual character motion
- [ ] Implement idle, walk, turn, reach, grasp, lift, swing, release, fall, sit, and stand.
- [ ] Implement transitions, timing curves, anticipation, and follow-through.
- [ ] Add facial and body expressions.
- [ ] Retarget selected motions to a second character.
- [ ] Produce a 5–10 second proof in which the character itself visibly performs multiple actions.

### Phase 4 — Props, physics, and environment
- [ ] Implement hand/prop attachment and release.
- [ ] Add gravity, collision, and selected joint constraints.
- [ ] Synchronize character motion with prop motion.
- [ ] Add simple environment reactions.
- [ ] Validate interactions under different timings and poses.

### Phase 5 — Director timeline and continuity
- [ ] Convert story beats into structured action tracks.
- [ ] Coordinate characters, props, environment, camera, and transitions.
- [ ] Validate shot-to-shot character and scene continuity.
- [ ] Add optional audio event synchronization.

### Phase 6 — Rendering and production validation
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

## Non-goals for the first milestone

- Building a general-purpose video editor or dashboard.
- Replacing the main story-orchestration project.
- Requiring a paid cloud video-generation API.
- Treating pan/zoom, transitions, or animated captions as character animation.
- Building a full 3D character pipeline before the 2D workflow is proven.
- Integrating every research repository or framework listed above.

## Progress tracking

Implementation status must be updated in this README as work proceeds. Mark a task complete only when its code, tests, and relevant proof exist in this repository. Keep research candidates separate from selected dependencies, and record blockers and corrections explicitly.

**Definition of success:** a user supplies a character reference and story actions; VideoMason-TS prepares the character, creates a usable rig, animates meaningful actions and interactions, and produces a coherent, validated MP4.
