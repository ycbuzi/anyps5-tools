# #27698 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46901578090
head 4b5ccab82d merged into main fc294cbbb5 as 62d93c8425; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 479s; 16 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_driver_sample_order_planning","agc_pipeline_cache_file"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_driver_sample_order_planning","agc_pipeline_cache_file"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_driver_sample_order_planning","agc_pipeline_cache_file"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_driver_sample_order_planning","agc_pipeline_cache_file"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_driver_sample_order_planning
result: regression

## gate.log (end)
```
16 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
