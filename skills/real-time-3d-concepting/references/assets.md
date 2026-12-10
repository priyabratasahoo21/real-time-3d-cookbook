# Asset recipes

## Space and props

1. Block out the critical route at player scale. Include the camera or avatar, collision dimensions, equipment and door sweeps. Review in a plan view and at the actual viewing height. Try the route with obstructions, lower reach, and approach from an angle.
2. Art-pass one representative module. Set material response, lighting, silhouette, and text contrast under the runtime camera. Then replicate the kit and profile it at expected density.
3. Specify moving parts by state and name. Set pivots, sockets, limits and collision before detailing. For a fridge, test focus with the door shut, hinge motion, hold/release, cart clearance, and item visibility through glass.
4. Check repeated geometry and labels at the distance they will be used. Prefer shared or instanced geometry where appropriate. Confirm the interaction identity, collider and visual match after batching.

## Characters

1. Start from role, scene, scale, silhouette, outfit, expression and motion requirements. Review front, side and three-quarter poses as well as the gameplay camera.
2. Decide if the character needs an articulated proxy or a deforming runtime mesh. For production, check topology and skin weights through shoulders, elbows, wrists, fingers, hips, knees, and face where applicable.
3. Test idle to walk, turn and stop, talk and listen, reach and grip, and any reaction. Inspect weight transfer, planted feet, gaze, contact, clothing clips, recovery, and consistency with the navigation body.
4. Choose runtime levels of detail and simplified rigs or animation updates where measured scene cost warrants them. Establish budget in a scene with the expected visible population.

## Source to runtime

Complete a representative asset before estimating mass production. Decide modeling, topology or retopology, UVs, baking, materials, rigging, collider and export requirements according to use. Verify units, orientation, texture color space, pivots, collisions, skinning, and playback in the actual scene. Preserve editable source, the correct runtime export, approved settings, rights, revision, and the integration example. Use an appropriate file validator where available, such as the [glTF validator](https://github.khronos.org/glTF-Validator/) for glTF.

Blender is a source authoring option. Three.js, Unity, and Unreal can provide the runtime or test scene. Resolve import format and XR stack from the project. Test a clean import before standardizing the path.
