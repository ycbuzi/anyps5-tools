# #29089 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47459063975
head 73e36431fe merged into main 7eb6507907 as 306275b88d; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 1496s; 29 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_driver_pipeline_enqueue_report","agc_pipeline_cache_file"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_driver_pipeline_enqueue_report","agc_pipeline_cache_file"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_driver_pipeline_enqueue_report","agc_pipeline_cache_file"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_driver_pipeline_enqueue_report","agc_pipeline_cache_file"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_driver_pipeline_enqueue_report
result: regression

## gate.log (end)
```
29 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
