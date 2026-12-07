# #29581 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47817885480
head a70e0882d3 merged into main 65164012bc as 5459ae5c50; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 1588s; 4 tests (AGC), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_memory_budget agc_memory_budget_7110 agc_memory_budget_above agc_memory_budget_huge agc_memory_budget_invalid agc_memory_budget_unset agc_memory_budget_zero
result: clean
