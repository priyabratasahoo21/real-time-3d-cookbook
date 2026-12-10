# Interaction and VR review

## Player hands, input, and feedback

1. Separate action state and input mapping. Document desktop, controller, and tracked hand behavior as applicable. Associate a focused ray hit with the actual interaction target. Give small or neighboring choices usable hit areas and spacing.
2. Design close-up hands in proportion to the wrist and object. Check open, aim, pinch, grip, and release. Blend the pose, maintain contact and a believable finger silhouette, and degrade gracefully when tracking data is absent. Mark simulated desktop or emulator input as such.
3. Specify eligibility, focus, actuation, held state, success, blocked feedback, tracking loss, cancellation, and retry. Pair color with an outline, shape, label or motion. Give operation confirmation visually and use sound or controller haptics as appropriate.
4. When a hold spans frames or a branch, commit once and require release before a new activation. When dropping or changing inputs, resolve the held item exactly once. Verify duplicate scans, failed payment, and retries have consistent state.
5. For dialogue, record speaker, prompt, visible replies, gating conditions, consequences, and next node. Test quiet and busy backgrounds, neighboring hit areas, clear hover, and a long localized string. Let players look around and find the conversation again. Evaluate contrast, spacing, and stage position before one universal layout.

## Eye level, comfort, and device evidence

- Keep a configurable desktop eye-height preset. In VR, use the tracked pose and the project’s floor-reference setup. Check floor alignment, real-world scale, recentering and no duplicated eye offset. Avoid forcing a head turn or moving the scene to simulate a correction.
- Test shorter and taller standing users and seated play. Run the full task at each applicable posture. Offer an alternate reach path for required controls when feasible. Check physical boundary and locomotion responsibilities separately.
- Review failure paths with each supported input: lost or regained tracking, cancellation, interrupted hold, accidental repeats, device sleep and resume, re-entry, and input switching where supported.
- Use an emulator for wiring and predictable regressions. Use the actual target to validate tracking, readability, comfort, sustained performance, and distribution. Log device, build, runtime version, input, posture, scene and relevant settings. Compare CPU/GPU timings and missed frames on a reproducible route, using the project’s target frame period.
- Verify each required delivery route individually. For web XR this can include hosted HTTPS and headset loopback with offline bundles. For Unity or Unreal this can include a signed native device build.

References for implementation choices: [WebXR geometry and reference spaces](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API/Geometry), [Meta WebXR hands](https://developers.meta.com/vr/documentation/web/webxr-hands/), [Meta WebXR performance tooling](https://developers.meta.com/vr/documentation/web/webxr-perf-tools/).
