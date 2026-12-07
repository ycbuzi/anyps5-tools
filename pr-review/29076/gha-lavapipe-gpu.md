# #29076 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47720378639
head d615ca9653 merged into main 83a772b4df as d1ebe092b2; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 2599s; 7 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_shader_table_repeat_counter_off agc_shader_table_repeat_counter_on
result: clean
