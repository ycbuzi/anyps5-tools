# #28385 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46403408342
head f513a45dc0 merged into main dd5412d54e as 8ec8c1d6e9; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 681s; 6 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_worker_affinity","agc_worker_affinity_explicit"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_worker_affinity","agc_worker_affinity_explicit"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_worker_affinity","agc_worker_affinity_explicit"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_worker_affinity","agc_worker_affinity_explicit"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_worker_affinity_explicit
result: regression

## gate.log (end)
```
6 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
