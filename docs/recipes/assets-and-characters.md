# Props, characters, and production assets

## Model an interactive prop

1. Define true dimensions, closest view, recognizable features, count visible, moving parts, and required states.
2. Block the prop and name its moving parts. Place pivots, interaction points, sockets, and simple colliders before detailing. Set limits for a joint or hinge.
3. Test open, close, approach, interrupt, hold, release, and repeat as appropriate. Evaluate sweep clearance and recovery when a path is blocked.
4. Finish one representative asset with runtime topology, UVs, material settings, and textures. Bake high-frequency detail if it improves quality at a practical cost. Build variants or levels of detail where measurements justify them.
5. Verify in the target runtime. Check transform, collision, text contrast, material response, the expected number visible, and lighting.

**Approval** — The object is recognizable, its geometry and collision agree, and its success and failure states reproduce in the normal scene.

## Design and animate a character

1. Write the character's role, personality, and scene objective. List the actions and expressions that communicate intent to the player.
2. Draw or model front, side, and three-quarter silhouettes. Compare face, body proportions, clothing, and accessories in neutral light and scene light from the gameplay camera.
3. Choose the rig and mesh deformation strategy. Check shoulder, elbow, wrist, finger, hip, knee, and facial motion as applicable. Use pose ranges to find bad weights, collapsed joints, and clothing clipping.
4. Create or retarget the role's clips. Test idle, walk, turn, speak, listen, reach, grip, release, and the relevant reaction. Inspect foot contact, weight transfer, hand contact, gaze, and transitions.
5. Rehearse with the player, prop, and navigation. Check the actor's personal space, pose and gaze at different eye levels, and whether movement and collision stay aligned. Treat close-up acting and repeated crowd movement as distinct runtime workloads.

**Approval** — The character reads clearly in the scene. Poses and transitions communicate the role. Contact points, hands, clothing, and props work through the expected motions.

## Production handoff

1. Finish one asset of representative complexity before estimating the remainder. Keep the editable source and record scale, axes, naming, dependencies, and rights.
2. Export with the target project's format and settings. Validate the file where tooling exists and re-import or preview from the same loading path the game uses.
3. Check pivots, sockets, materials, textures, skeleton and clips, collision, and source-to-runtime reproducibility. Keep scene-side setup that is outside the export with the sample scene or asset record.
4. Measure cost in the scene before replicating the asset. Consider geometry, memory, render submissions, shadows, transparency, animation updates, physics, and loading spikes. Profile the bottleneck before reducing fidelity.

**Handoff** — Editable source, runtime export, regeneration settings, materials and rights, sample scene, test evidence, and remaining decisions. [Khronos glTF validation workflow](https://github.khronos.org/Vulkan-Site/tutorial/latest/Advanced_glTF/Tooling_Production_Pipeline/03_validation.html)
