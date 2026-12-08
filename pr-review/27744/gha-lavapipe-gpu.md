# #27744 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47942549692
head 71f5f6378c merged into main e8dd4e0d22 as 509b99e1a5; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 888s; 5 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_shader_shared_table_resolution_inputs agc_shader_shared_table_resolution_inputs_verified agc_shader_table_decode_memo_guest_mode
result: clean
