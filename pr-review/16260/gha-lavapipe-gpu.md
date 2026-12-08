# #16260 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48067882742
head f292dc14b3 merged into main d80787d443 as dcda03d974; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 1741s; 5 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_driver_frame_replay_mapper_window_access_upgrade agc_driver_frame_replay_mapper_window_deltas agc_driver_frame_replay_mapper_window_deltas_watched agc_driver_frame_replay_mapper_window_edge_settlement agc_driver_frame_replay_mapper_window_page_settlement agc_driver_frame_replay_mapper_window_trapped_stall agc_driver_frame_replay_shader_host_cache_hit shader_special_registers
result: clean
