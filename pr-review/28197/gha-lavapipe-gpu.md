# #28197 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46327420533
head cf8530434e merged into main b3856362f3 as 8b316a3195; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 719s; 19 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_first_save","agc_pipeline_cache_external_merge","agc_pipeline_cache_setting"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_first_save","agc_pipeline_cache_external_merge","agc_pipeline_cache_setting"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_first_save","agc_pipeline_cache_external_merge","agc_pipeline_cache_setting"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_pipeline_cache_first_save","agc_pipeline_cache_external_merge","agc_pipeline_cache_setting"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_pipeline_cache_external_merge agc_pipeline_cache_first_save agc_pipeline_cache_setting
result: regression

## gate.log (end)
```
19 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
