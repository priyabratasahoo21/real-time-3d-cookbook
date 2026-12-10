# Tool adapters

Choose a source authoring tool, an interchange format, and a runtime according to the project. Keep scale, pivots, animation clips, collision, and approved behavior in the asset contract.

| Tool | Common role | Verification |
|---|---|---|
| Blender | Source mesh, UVs, materials, rig, weight tests, animation | Inspect extreme poses and clean export. Load the result into the chosen runtime. |
| Three.js | Browser scene, WebXR input where available, runtime interactions and UI | Verify loaded assets, mouse and XR paths, secure origins, and the target browser/headset. |
| Unity | Asset import, scenes, animation and collision, gameplay and selected XR stack | Verify importer settings, rig mapping, scene/prefab behavior, and a device build. |
| Unreal Engine | Blockout, level art, mesh and animation import, gameplay and selected XR stack | Verify import, collision, animation and Blueprint or code behavior in the packaged device build. |

For a browser delivery, GLB is one option when supported by the project. For an engine project, use the team's chosen importer and conventions. Document which collision, gameplay and rig data travel in the export and which are recreated by the engine. A clean import and target build are the handoff test.
