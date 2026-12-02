# #28638 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46866128282
head 209118bc2c merged into main fc294cbbb5 as 9249619be9; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 635s, failed targets 0; run 1: 99% tests passed, 6 tests failed out of 7498; run 2: 99% tests passed, 5 tests failed out of 7498
failing on main too: agc_pipeline_cache_mapped_stress guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_redundant_value_elimination agc_spirv_module
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
3998/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   17.78 sec
          Start 4010: agc_shader_table_keep
3999/7498 Test #4009: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.16 sec
          Start 4011: agc_shader_table_snapshot_reuse
4000/7498 Test #4007: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.68 sec
          Start 4012: agc_shader_region_merge
4001/7498 Test #4010: agc_shader_table_keep .....................................................................................................   Passed    0.21 sec
          Start 4013: agc_shader_table_snapshot_reuse_unmasked
4002/7498 Test #4011: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.29 sec
          Start 4014: agc_driver_image_table_vouched_lookups
4003/7498 Test #4012: agc_shader_region_merge ...................................................................................................   Passed    0.24 sec
          Start 4015: agc_driver_image_table_vouch_queued_draws
4004/7498 Test #4014: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.02 sec
          Start 4016: agc_shader_type_zero_image_materialization
4005/7498 Test #4015: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.01 sec
          Start 4017: agc_shader_frontend_pair
4006/7498 Test #4013: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.33 sec
          Start 4018: agc_shader_quad_mask_no_demote
4007/7498 Test #4016: agc_shader_type_zero_image_materialization ................................................................................   Passed    0.22 sec
          Start 4019: agc_shader_spanned_shuffle_memory
4008/7498 Test #4017: agc_shader_frontend_pair ..................................................................................................   Passed    0.23 sec
          Start 4020: agc_shader_frontend_pair_off
4009/7498 Test #4019: agc_shader_spanned_shuffle_memory .........................................................................................   Passed    0.12 sec
          Start 4021: agc_shader_result_memo_budget
4010/7498 Test #4018: agc_shader_quad_mask_no_demote ............................................................................................   Passed    0.26 sec
          Start 4022: agc_shader_result_memo_budget_threads
--
  29/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.04 sec

          Start  379: pr_overlap_merge_bases
  30/7498 Test  #367: pr_overlap_exports ........................................................................................................   Passed   15.97 sec
          Start  864: title_run
  31/7498 Test  #221: conventions_debt_fragments ................................................................................................   Passed   17.82 sec
          Start 6800: guest_raise_exception
  32/7498 Test #4320: guest_avplayer ............................................................................................................   Passed   15.95 sec
          Start 4327: avplayer_http_patched_modules
  33/7498 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   12.85 sec
          Start  382: pr_overlap_names
  34/7498 Test #6800: guest_raise_exception .....................................................................................................   Passed   13.36 sec
          Start  219: conventions_unknown_nids
3953/7498 Test #3960: agc_redundant_value_elimination ...........................................................................................***Failed    0.17 sec
[shader-disk-cache] D:\a\AnyPS5\AnyPS5\build\tests\shader_cache\53774de4d1c669df (source version 53774de4d1c669df, format 98)
  6 pure instructions repeat an earlier one in their block of the 1655-word module
a wave64 shader that reads one register in several float operations computes nothing twice in a block

          Start 3964: agc_runtime_switches_refused
3954/7498 Test #3962: agc_relocation_runs .......................................................................................................   Passed    0.14 sec
          Start 3965: agc_runtime_switches_rotated
3955/7498 Test #3963: agc_runtime_switches ......................................................................................................   Passed    0.11 sec
          Start 3966: agc_sample_bit_descriptor
3956/7498 Test #3965: agc_runtime_switches_rotated ..............................................................................................   Passed    0.07 sec
          Start 3967: agc_scalar_select_mask
3957/7498 Test #3964: agc_runtime_switches_refused ..............................................................................................   Passed    0.10 sec
          Start 3968: agc_screenshot
3958/7498 Test #3966: agc_sample_bit_descriptor .................................................................................................   Passed    0.14 sec
          Start 3969: agc_screenshot_trigger
3959/7498 Test #3967: agc_scalar_select_mask ....................................................................................................   Passed    0.11 sec
          Start 3970: agc_structurizer
3960/7498 Test #3968: agc_screenshot ..............
```
