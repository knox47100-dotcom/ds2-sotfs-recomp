# POCO C71 / Mali-G57 compatibility work

## Target device

- Xiaomi POCO C71
- Unisoc T615
- ARM64 Android 15
- Mali-G57 GPU
- Vulkan 1.3 reported by the device
- 3 GB physical RAM (low-RAM Android device)

## Goal

Investigate whether the Android Vulkan renderer can run reliably on this Mali-G57 device, then optimize for a 30 FPS target with a 25 FPS minimum target where the hardware permits it.

**This is a target, not a performance guarantee.** The upstream project currently reports Mali-G57 devices as too slow or unable to start. No POCO C71 benchmark is available yet. A frame-rate claim must wait for repeatable on-device measurements in the same scenes, including a thermally warmed run.

## Work plan

1. Establish a reproducible baseline on the POCO C71: startup result, renderer/device strings, Vulkan capabilities, frame-time percentiles, memory use, temperature and crash logs.
2. Verify the existing system Vulkan driver path first. Do not assume Turnip is compatible with Mali; Turnip is an Adreno-focused driver.
3. Add or expose a conservative Mali profile only where the renderer supports a valid capability check. Keep a safe fallback path; do not force unsupported Vulkan extensions or formats.
4. Profile GPU-bound and CPU-bound scenes separately. Test render scales from 360p upward, 30 FPS pacing, reduced post-processing/AA, and shader/pipeline cache behavior.
5. Audit texture and render-target allocation, transient buffers, and streaming spikes for peak memory. Prefer bounded caches and graceful fallback over risky global quality changes.
6. Run repeatable tests in Things Betwixt, Majula, and a demanding outdoor scene. Record average FPS, 1% lows, frame-time spikes, thermal throttling, crashes and visual correctness.
7. Only advertise a 25–30 FPS profile if the device sustains it across the agreed test scenes after thermal soak. Otherwise publish measured results and the best stable settings.

## Acceptance checklist

- [ ] App starts and renders correctly on Mali-G57 using the system driver.
- [ ] No black screen, corrupted shaders, or Vulkan device-loss errors.
- [ ] Stable save/load and audio.
- [ ] Peak memory remains within a safe budget for a 3 GB low-RAM phone.
- [ ] 30 FPS cap behaves correctly; report measured average and 1% low.
- [ ] Thermal-soak test completed; no unsupported FPS guarantee.

## Important constraints

This branch must remain a source-code fork only. It must not include copyrighted game data, disc images, keys, or proprietary driver binaries. Keep upstream licensing and third-party notices intact.


## Implemented in this branch

- Android device profiling now recognizes Unisoc T615 and UMS9230 identifiers when the Mali GPU node is present but its sysfs model string is unreadable.
- Those devices receive an explicit conservative Mali-G57-class first-start profile: 360p / 30 FPS. This is a compatibility/default-selection improvement, not a measured performance improvement or an FPS guarantee.
- Existing user-selected render height and frame rate remain untouched by the first-start seeding logic.
- Runtime validation and benchmark data are still required before changing Vulkan feature defaults or claiming 25–30 FPS.


## Upstream Mali-G57 evidence

The upstream project's issue #32 reports a Galaxy A07 with MT6789 / Mali-G57 MC2. Its maintainer notes that this is among the weakest GPUs tested, and expects performance below 30 FPS even at 360p / 30. The recommended comparison is the phone's own Arm system driver versus PanVK; the maintainer also recommends leaving the two experimental Mali toggles off because prior tests did not improve FPS and relaxed/16-bit vertex outputs can visibly degrade nearby textures.

For the POCO C71, therefore:
- Start with the phone's built-in Arm Vulkan driver, not PanVK.
- Start at 360p with the 30 FPS cap.
- Keep experimental Mali compatibility switches off for the first baseline.
- Compare one setting at a time only after the baseline logs are saved.

This evidence makes a guaranteed 25–30 FPS especially uncertain. The T615/G57 variant and its clock limits may differ from MT6789/G57 MC2, so only on-device measurements can settle it.
