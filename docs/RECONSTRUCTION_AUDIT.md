# Reconstruction modernization audit

This branch isolates fixes from the original `main` implementation.

## Confirmed code defects

1. `PointCloudRenderPass.update()`: the wraparound upload computes the first segment as `100_000 - dirtyCount`, rather than `100_000 - dirtyBegin`. This can skip or corrupt uploaded points.
2. `PointCloudExporter.kt`: each row contains an explicit newline and is followed by `writer.newLine()`, producing blank lines.
3. `PointCloudExporter.kt`: the accumulated ring buffer is exported from index zero without rotating at the write pointer. Once full, the data is not in acquisition order.
4. `MainActivity.kt`: device-dependent width, height, and FOV are hardcoded, and startup requires exact float equality against recorded FOV values.
5. `MainActivity.kt`: `viewpointFlow.value.pose` is sampled while processing a depth state independently. This is not proof of capture-time synchronization and can cause ghosting.
6. The acquired depth image is only sampled with a limited random pattern. Source calibration assumptions and actual depth uncertainty remain unresolved.

## Proposed milestones

- M1: Fix buffer wrap, export formatting, and unit tests.
- M2: Add runtime capability and timing diagnostics with a structured log export.
- M3: Use depth-associated FOV and pose if supported by the headset's OpenXR runtime, falling back explicitly to approximate calibration.
- M4: Introduce confidence-weighted spatial accumulation and quantify plane/sphere errors against known geometry.
- M5: Add immersive rendering, mesh reconstruction, and PLY/GLB export as separate features.

## Validation

Do not claim accurate metric geometry until hardware tests confirm projection, depth units, and frame synchronization. Verify runtime extension availability on Galaxy XR rather than assuming documentation implies support.
