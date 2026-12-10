# Real-Time 3D Concepting Cookbook

Design an asset or scene, answer the riskiest question with a small prototype, and gather the evidence a team needs to approve it. The workflow applies to real-time games, simulations, and immersive experiences. Author in Blender or an equivalent tool and review in the chosen Three.js, Unity, Unreal Engine, or other runtime.

## Start with one assignment

1. Pick a scene, prop, character gesture, or interaction.
2. Fill in the applicable [brief and specification](templates/briefs-and-specs.md).
3. Agree with a reviewer on one observable pass condition. Build the smallest test that can answer it.
4. Save the source revision, evidence, and decision in the [test and approval record](templates/test-and-approval.md).
5. Advance from concept approval to production handoff, then to target-device approval as the evidence permits.

## Recipes

| Recipe | Build or review |
|---|---|
| [1. Brief, references, and environment](docs/recipes/concept-and-environments.md) | Asset inventory, scale, sightlines, art direction, and an interactive blockout |
| [2. Props, characters, and production assets](docs/recipes/assets-and-characters.md) | Moving parts, character design, joints, deformation, acting, materials, and export |
| [3. Hands, interactions, and dialogue](docs/recipes/interactions-and-dialogue.md) | First-person hands, input, feedback, floating text, and branches |
| [4. Eye level, playable slice, and device tests](docs/recipes/vr-and-runtime.md) | Seated/standing review, target-device input, launch paths, and profiling |

[Tool adapters](docs/tool-adapters.md) explain where the authoring and runtime checks fit. The [Dinner Before Kickoff worked example](examples/dinner-before-kickoff/README.md) walks through a supermarket fridge, a character gesture, shopping, and a branching conversation. It records the desktop checks we ran and the headset work still to do.

## Use the companion skill

The [portable skill](skills/real-time-3d-concepting/SKILL.md) is the shared source. Both agents can use it from this repository through their project skill directories.

| Where | How |
|---|---|
| Codex in this checkout | Invoke `$real-time-3d-concepting`. |
| Claude Code in this checkout | Invoke `/real-time-3d-concepting`. |
| Another project | Copy the complete `skills/real-time-3d-concepting` folder into that project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. |
| Claude custom skill upload | ZIP the portable folder with `real-time-3d-concepting/SKILL.md` under the archive's top-level directory. Upload it where custom skills are available. |

Try: “Use the real-time 3D concepting skill to brief a hinged storage cabinet and give me an approval plan for desktop and seated VR.”

[Codex project skills](https://developers.openai.com/blog/skills-agents-sdk) · [Claude Code project skills](https://support.claude.com/en/articles/14554922-claude-code-user-faq) · [Claude custom skill packaging](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)
