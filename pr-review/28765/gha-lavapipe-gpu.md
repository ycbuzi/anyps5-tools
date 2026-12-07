# #28765 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47817885480
head ed4d66e142 merged into main 65164012bc as 5e05ccfb79; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 1815s; 8 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["agc_unit_shadow","agc_driver_unit_shadow","agc_driver_unit_shadow_budget"]}]
result: regression

## gate.log (end)
```
8 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
