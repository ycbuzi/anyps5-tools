# #17611 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48608670707
head 8031f09c3b merged into main 0f97b267fc as 08fb458c53; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 2315s; 30 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file"]}]
result: regression

## gate.log (end)
```
30 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
