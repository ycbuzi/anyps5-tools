# #22535 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46947268540
head 299eb324ca merged into main 5cf487d168 as 4a27dd4f29; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 370s; 14 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_memory_accounting","agc_memory_accounting_budget_cap","agc_memory_accounting_budget_floor","agc_memory_accounting_budget_snapshot","agc_deferred_memory_accounting","agc_driver_image_memory_hooks","agc_image_memory","agc_image_memory_accounting","video_out_flip_controls"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_memory_accounting","agc_memory_accounting_budget_cap","agc_memory_accounting_budget_floor","agc_memory_accounting_budget_snapshot","agc_deferred_memory_accounting","agc_driver_image_memory_hooks","agc_image_memory","agc_image_memory_accounting","video_out_flip_controls"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_memory_accounting","agc_memory_accounting_budget_cap","agc_memory_accounting_budget_floor","agc_memory_accounting_budget_snapshot","agc_deferred_memory_accounting","agc_driver_image_memory_hooks","agc_image_memory","agc_image_memory_accounting","video_out_flip_controls"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_memory_accounting","agc_memory_accounting_budget_cap","agc_memory_accounting_budget_floor","agc_memory_accounting_budget_snapshot","agc_deferred_memory_accounting","agc_driver_image_memory_hooks","agc_image_memory","agc_image_memory_accounting","video_out_flip_controls"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_deferred_memory_accounting agc_driver_image_memory_hooks agc_image_memory agc_image_memory_accounting agc_memory_accounting agc_memory_accounting_budget_cap agc_memory_accounting_budget_floor agc_memory_accounting_budget_snapshot
result: regression

## gate.log (end)
```
14 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
