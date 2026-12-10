# Hands, interactions, and dialogue

## Specify the interaction and response feedback

1. Define eligibility and one input-independent action. Map mouse, keyboard, controller, and tracked hands as appropriate.
2. Show which object is available and which is focused. Use clear changes in text, shape, outline, motion, or color. Make visible feedback carry essential information, optionally reinforced with sound or controller haptics.
3. Specify what happens on press, release, cancel, tracking loss, obstruction, repeat, and reset. Echo a successful change and give a usable next step on failure.
4. Use one source of truth for state that must stay consistent. For example, exactly one selected reply advances a branch, and exactly one accepted scan adds a physical item's price.
5. Test adjacent targets, repeated input, hands moving during a pinch, gesture held across a transition, and interrupted or unavailable input. Require a release before a new activation when the gesture would otherwise repeat.

## Build the player hands

1. Give the palm, wrist, thumb, and tapered fingers a readable silhouette from the player camera. Test open, point, pinch, grip, and release.
2. Check finger bends, thumb opposition, and grip points with the actual object. Test several object shapes and hand orientations. Keep a selectable target from jumping when the pose closes.
3. For indirect interaction, use the intended ray and show the target point. For direct interaction, check contact and deformation. Handle missing tracking data and return to a safe state.
4. Verify each supported input with the matching hardware. A mouse pose or simulated XR input can validate wiring and staging.

## Stage dialogue in the world

1. List the speaker, prompt, available replies, conditions, consequences, and next node. Map the intended success, detour, and incomplete routes.
2. Place readable text beside the character, within comfortable view. Use an outline, shadow, or local contrast when the scene is busy. Give each selectable reply a generous invisible hit area and a visible focused state.
3. Arrange choices so the player can scan them together. Try a forward arc for a small set and an additional row for longer sets. Provide a way to recover the text when the player looks away.
4. Test short and long lines, bright and patterned backgrounds, different eye heights, input loss and every required branch. Keep important consequences and replies observable in the scene or transcript.

**Approval** — A first-time player can identify the target, predict the next action, recognize success or failure, recover, and commit only once. [Meta on indirect interaction](https://developers.meta.com/vr/design/indirect_interactions_bp/) · [Game accessibility guidelines](https://learn.microsoft.com/en-us/gaming/accessibility/guidelines)
