# #20041 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47304333640
head 3f1bb663fa merged into main fa20db33be as 6ebfb5a73d; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 907s; 20 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":8,"problems":["agc_driver_address_draw_space_reuse_shadow_publish","agc_driver_address_draw_space_reuse_shadow_cpu_overwrite","agc_driver_address_draw_space_reuse_shadow_fresh"]},{"side":"candidate","iteration":1,"returncode":8,"problems":["agc_driver_address_draw_space_reuse_shadow_publish","agc_driver_address_draw_space_reuse_shadow_cpu_overwrite","agc_driver_address_draw_space_reuse_shadow_fresh"]},{"side":"candidate","iteration":2,"returncode":8,"problems":["agc_driver_address_draw_space_reuse_shadow_publish","agc_driver_address_draw_space_reuse_shadow_cpu_overwrite","agc_driver_address_draw_space_reuse_shadow_fresh"]},{"side":"baseline","iteration":2,"returncode":8,"problems":["agc_driver_address_draw_space_reuse_shadow_publish","agc_driver_address_draw_space_reuse_shadow_cpu_overwrite","agc_driver_address_draw_space_reuse_shadow_fresh"]}]
result: regression

## gate.log (end)
```
20 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
