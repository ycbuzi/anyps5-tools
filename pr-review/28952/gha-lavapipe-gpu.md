# #28952 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47569300207
head 79d49c26f6 merged into main e024c32460 as 5d35c607ff; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 1295s; 32 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_mapped_copy_valid","agc_mapped_copy_reset","agc_mapped_copy_partial","agc_mapped_copy_reuse","agc_mapped_copy_boundaries","agc_mapped_copy_hooks","agc_mapped_copy_compare-reset","agc_mapped_copy_compare-differs","agc_mapped_copy_compare-prefix"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_mapped_copy_valid","agc_mapped_copy_reset","agc_mapped_copy_partial","agc_mapped_copy_reuse","agc_mapped_copy_boundaries","agc_mapped_copy_hooks","agc_mapped_copy_compare-reset","agc_mapped_copy_compare-differs","agc_mapped_copy_compare-prefix"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_mapped_copy_valid","agc_mapped_copy_reset","agc_mapped_copy_partial","agc_mapped_copy_reuse","agc_mapped_copy_boundaries","agc_mapped_copy_hooks","agc_mapped_copy_compare-reset","agc_mapped_copy_compare-differs","agc_mapped_copy_compare-prefix"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget","agc_mapped_copy_valid","agc_mapped_copy_reset","agc_mapped_copy_partial","agc_mapped_copy_reuse","agc_mapped_copy_boundaries","agc_mapped_copy_hooks","agc_mapped_copy_compare-reset","agc_mapped_copy_c
left out (pass without opening Vulkan, so the gate cannot check them): agc_mapped_copy_boundaries agc_mapped_copy_compare-differs agc_mapped_copy_compare-prefix agc_mapped_copy_compare-reset agc_mapped_copy_hooks agc_mapped_copy_partial agc_mapped_copy_reset agc_mapped_copy_reuse agc_mapped_copy_valid
result: regression

## gate.log (end)
```
32 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
