# #29053 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48164778077
head 6937d3a9c5 merged into main dc51767e1b as ce0a74bdcb; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 1230s; 23 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_concurrent_save"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_concurrent_save"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_concurrent_save"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_concurrent_save"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_pipeline_cache_concurrent_save
result: regression

## gate.log (end)
```
23 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
