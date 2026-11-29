# #28118 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46283923744
head 957cdbd0f7 merged into main 6f6f6c8e6b as c823b3951f; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 0 in 1158s; 17 tests (AGC), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_command_state agc_driver_covered_centroid_state agc_driver_dual_source_blend_state agc_driver_single_sample_dither_state
result: clean
