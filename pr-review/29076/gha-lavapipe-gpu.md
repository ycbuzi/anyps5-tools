# #29076 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47546088905
head 117cd7e6f3 merged into main 048bd28f30 as 51d5124fac; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 1181s; 29 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file"]}]
result: regression

## gate.log (end)
```
29 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
