# #20519 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47593772399
head 9df6ebfdde merged into main d89e8c4fb4 as 3c102f1bed; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 1004s; 31 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_gcn_image_format","agc_gcn_vopc_decode"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_pipeline_cache_file","agc_gcn_image_format","agc_gcn_vopc_decode"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_gcn_image_format","agc_gcn_vopc_decode"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_pipeline_cache_file","agc_gcn_image_format","agc_gcn_vopc_decode"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_gcn_image_format agc_gcn_vopc_decode
result: regression

## gate.log (end)
```
31 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
