# #21238 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46365145594
head f554482d90 merged into main 63ee1c120a as 9d673f5621; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 435s; 19 tests (AGC, Vulkan), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_dcc_key_sharing","agc_display_buffer_dcc"]},{"side":"candidate","iteration":1,"returncode":8,"problems":["agc_dcc_key_sharing","agc_display_buffer_dcc","agc_driver_recorder"]},{"side":"candidate","iteration":2,"returncode":8,"problems":["agc_dcc_key_sharing","agc_display_buffer_dcc","agc_driver_recorder"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_dcc_key_sharing","agc_display_buffer_dcc"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_dcc_key_sharing agc_display_buffer_dcc
result: regression

## gate.log (end)
```
19 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
