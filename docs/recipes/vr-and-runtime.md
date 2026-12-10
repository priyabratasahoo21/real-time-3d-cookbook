# Eye level, playable slice, and target-device tests

## Eye level and reach

1. Choose world units and mark the floor. Keep an adjustable desktop camera preset. For VR, use the runtime's tracked head pose and suitable floor reference. Avoid adding a desktop eye-height offset to a floor-relative tracked pose.
2. Confirm floor and hand alignment at entry, recentering, and re-entry. Identify required tools and UI. Check the line of sight and physical reach of each one from seated, shorter standing, and taller standing viewpoints.
3. Offer alternate reach for required actions where appropriate, such as a closer control or an indirect ray. Keep conversations readable at the playing distance, stable in the world, and easy to find after looking away.
4. Test all locomotion modes, including any snap turn, teleport, or smooth move. Check clear landings, comfort, and collision. Runtime collision governs virtual motion, while the headset boundary governs physical play space.

## Build and verify a representative slice

1. Connect one start-to-finish route. Include one representative character, prop, UI state, and recovery path at enough fidelity to test the hardest questions.
2. Test desktop or editor preview for route, collisions, branching, input, and state resets. Use automated checks for stable rules where useful.
3. If there is an emulator, test wiring, basic XR session flow, and repeatable regressions. Record simulated input as simulation.
4. On the target device, repeat the required route per supported input and posture. Check both hands when available, lost tracking, switching, interrupted holds, exit and re-entry, and sleep/resume.
5. Profile a dense scene and a sustained route with a chosen frame-time target, repeatable settings, and CPU/GPU evidence. Record frame-time spikes, dropped frames, and scene conditions. Use the measured bottleneck to prioritize changes.
6. Verify each intended release path. Test browser and native packages separately when both ship. Record secure-context and offline behavior where applicable, and check launch, resume, and a second full run.

**Approval** — The tested target build completes the route with each required posture and input. Logs include version, hardware, settings, expected and observed outcomes, and performance evidence. Unavailable devices or build paths remain pending.

[WebXR floor references](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API/Geometry) · [Meta browser XR profiling tools](https://developers.meta.com/vr/documentation/web/webxr-perf-tools/)
