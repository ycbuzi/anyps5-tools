# #28487 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47026366323
head 2565a71a98 merged into main 6a7918a6bc as ddf3fa3748; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 729s; 27 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file"]}]
result: regression

## gate.log (end)
```
27 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
