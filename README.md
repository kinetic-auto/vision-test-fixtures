# vision-test-fixtures

Static test fixtures for [`kinetic-auto/vision_inference`](https://github.com/kinetic-auto/vision_inference) (private).

This repo is **public** so the vision service's `/multi_analyze` integration tests
and manual smoke tests can fetch these files anonymously via
`raw.githubusercontent.com`.

## Files

| File | Purpose |
| --- | --- |
| `high_res.jpg` | RGB-only test image (no depth, no intrinsics) |
| `pc8_rectified.png` | RGB image paired with `pc8_depth.npy` + `pc8_intrinsics.json` |
| `pc8_depth.npy` | `(1024, 1536)` float32 depth map in metres (NaN = invalid) |
| `pc8_intrinsics.json` | Camera intrinsics (`fx`, `fy`, `cx`, `cy`, `baseline`) for `pc8_rectified.png` |

## URLs

```
https://raw.githubusercontent.com/kinetic-auto/vision-test-fixtures/main/high_res.jpg
https://raw.githubusercontent.com/kinetic-auto/vision-test-fixtures/main/pc8_rectified.png
https://raw.githubusercontent.com/kinetic-auto/vision-test-fixtures/main/pc8_depth.npy
https://raw.githubusercontent.com/kinetic-auto/vision-test-fixtures/main/pc8_intrinsics.json
```

Do not delete or move these files — downstream tests reference the paths above.
