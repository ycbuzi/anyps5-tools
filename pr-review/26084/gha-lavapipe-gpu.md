# #26084 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46461642428
head 31e0c79cde merged into main 9a1d772cf1 as 3cc15132a3; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 608s; 16 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_put_off"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_put_off"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_put_off"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_put_off"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_pipeline_cache_put_off
result: regression

## gate.log (end)
```
16 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
