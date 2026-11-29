# #26012 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46239924048
head 59ed84ad16 merged into main 1f56d72520 as a3c8ae8c08; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 0 in 1064s; 5 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_gcn_color_target agc_gcn_decode agc_gcn_vop3_compare_true agc_mubuf_lds_decode agc_shader_cache_housekeeping_plain agc_shader_cache_housekeeping_plain-long agc_shader_disk_cache_pack_ownership agc_shader_empty_table_resolution agc_shader_helpers agc_shader_nested_parent_scan_budget agc_shader_nested_sampler_snapshot_retry agc_shader_nested_snapshot_retry agc_shader_prebuilt_discovery_plain agc_shader_prebuilt_discovery_plain-long agc_shader_prebuilt_discovery_relative agc_shader_shared_table_resolution agc_shader_table_binding_growth agc_shader_table_keep agc_shader_table_resolution_growth agc_vop1_sdwa_move_decode agc_vop2_encoding_decode agc_vop3_interp_decode agc_wave_control_decode shader_buffer_address shader_cache_file_read shader_image_overwrite_proof shader_ir_use_rewrite shader_memory_decoder_tolerance shader_operand_types shader_ssa_pass_reads
result: clean
