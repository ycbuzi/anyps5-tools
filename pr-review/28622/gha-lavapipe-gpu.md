# #28622 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46818512440
head 0f02ed6802 merged into main 68d65e6b14 as 20746d6f12; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 601s; 4 tests (AGC), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_preparation_inputs_capture-write-failure agc_preparation_inputs_concurrent agc_preparation_inputs_disabled agc_preparation_inputs_enabled agc_preparation_inputs_failure agc_preparation_inputs_failure-only agc_preparation_inputs_selected agc_preparation_inputs_write-failure agc_profile_output
result: clean
