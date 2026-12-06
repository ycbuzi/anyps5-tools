# #28279 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47689170685
head efef29e583 merged into main 195bf91978 as 38222573a6; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 1170s; 5 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_driver_frame_replay_gpu_only_range agc_driver_frame_replay_gpu_read_only_range agc_driver_frame_replay_gpu_write_header agc_driver_frame_replay_host_owner agc_driver_frame_replay_legacy_gpu_range agc_driver_frame_replay_mapper_host_range agc_driver_frame_replay_overlapping_range_access agc_driver_frame_replay_overlapping_range_access_reverse agc_driver_frame_replay_recorded_access_upgrade agc_driver_frame_replay_recorded_gpu_write_access agc_driver_frame_replay_registered_range_access agc_driver_frame_replay_shader_prologue_partial agc_driver_frame_replay_unregistered_range agc_driver_frame_replay_unsorted_host_ranges
result: clean
