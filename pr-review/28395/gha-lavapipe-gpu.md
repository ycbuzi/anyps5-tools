# #28395 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46420181166
head de45850b69 merged into main 809a271099 as a580318fd3; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 708s; 13 tests (AGC, Vulkan), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_performance_overlay_statistics","agc_performance_overlay_statistics_configured_trace_count","agc_performance_overlay_device_selection_cpu"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_performance_overlay_statistics","agc_performance_overlay_statistics_configured_trace_count","agc_performance_overlay_device_selection_cpu"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_performance_overlay_statistics","agc_performance_overlay_statistics_configured_trace_count","agc_performance_overlay_device_selection_cpu"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_performance_overlay_statistics","agc_performance_overlay_statistics_configured_trace_count","agc_performance_overlay_device_selection_cpu"]}]
left out (pass without opening Vulkan, so the gate cannot check them): agc_performance_overlay_device_selection_cpu agc_performance_overlay_statistics agc_performance_overlay_statistics_configured_trace_count
result: regression

## gate.log (end)
```
13 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
