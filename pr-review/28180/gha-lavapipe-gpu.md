# #28180 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46216579618
head 4108f54704 merged into main d71093d47d as cddc93ae1b; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 0 in 955s; 4 tests (AGC), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_write_tracking agc_write_tracking_generation_wrap agc_write_tracking_import_keeps_read_traps agc_write_tracking_import_over_read_traps agc_write_tracking_mark_order
result: clean
