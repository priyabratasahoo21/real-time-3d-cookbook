# Templates and worked example

## Project brief

- Experience, audience, and camera —
- Player action and first complete route —
- Authoring tool, runtime, target platform, and supported inputs —
- Annotated references and rights status —
- Key questions, deferred work, owner and reviewer —
- Minimum evidence for approval —

## Asset record

- Asset, revision, source path, and owner —
- Scale, closest view, visible population, art and reference —
- Geometry, materials, and motion requirements —
- Pivots, sockets, colliders, rig and clips where applicable —
- Performance target and in-scene test conditions —
- Export settings, dependencies, rights, and sample scene —
- Reviewer and observable pass criteria —

## Interaction and feedback

| State or action | Input and conditions | Visible cue | Optional sound or haptic cue | State update or recovery |
|---|---|---|---|---|
| Aim or focus | | | | |
| Select or grab | | | | |
| Release or complete | | | | |
| Block, cancel or lose tracking | | | | |

## Test and decision

- Case ID, build or revision, tester, date —
- Device, OS, runtime and version, launch route, input, posture —
- Starting state, steps, expected, and observed —
- Evidence and result (pass, fail, blocked, or not run) —
- Checkpoint (concept, production, target device) and decision —
- Open work, owner, and retest —

## Worked example

A seated or standing shopper identifies milk, opens a hinged fridge, grabs one carton, puts it in a cart, scans, pays, and sees one receipt. Start with a rough cabinet, a door collider, a recognizable carton, and a stub checkout. Test selection and drop first. Test occlusion, interrupt a grab, scan the same carton twice, and try to pay before scanning. Check each supported input path. The scene passes when the item is readable, the action is reachable, feedback identifies state and next step, and payment records the carton exactly once.

In the earlier supermarket preview, a desktop mouse test verified one apple purchase and desktop dialogue branches. That evidence leaves physical Quest device checks, a single integrated route, and production assets open. Use those labels in example decisions rather than claiming that the whole experience passed.
