# #21199 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48267837571
head 17133d5c71 merged into main 570abbae80 as 361c408d76; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1228s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 8374; run 2: 99% tests passed, 2 tests failed out of 8374
failing on main too: guest_software_version_missing
new failures: agc_formatted_buffer_once
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress guest_fios2

## failure output
```
4412/8374 Test #4419: agc_formatted_buffer_once .................................................................................................***Failed    0.22 sec
formatted buffer once: 2 more formatted loads from a GPU-selected descriptor added 916 SPIR-V words to a 9128-word module

          Start 4424: frame_capture_minimize_shard_2
4413/8374 Test #4421: agc_frame_capture_filter ..................................................................................................   Passed    0.25 sec
          Start 4425: agc_frame_capture
4414/8374 Test #4425: agc_frame_capture .........................................................................................................   Passed    0.22 sec
          Start 4426: agc_frame_capture_reuse
4415/8374 Test #4426: agc_frame_capture_reuse ...................................................................................................   Passed    0.37 sec
          Start 4427: agc_frame_dump_io
4416/8374 Test #4427: agc_frame_dump_io .........................................................................................................   Passed    0.20 sec
          Start 4428: agc_frame_limit
4417/8374 Test #4428: agc_frame_limit ...........................................................................................................   Passed    0.10 sec
          Start 4429: agc_gcn_color_target
4418/8374 Test #4429: agc_gcn_color_target ......................................................................................................   Passed    0.20 sec
          Start 4430: agc_gcn_decode
4419/8374 Test #4430: agc_gcn_decode ............................................................................................................   Passed    0.18 sec
          Start 4431: agc_gcn_ds_decode
4420/8374 Test #4431: agc_gcn_ds_decode .........................................................................................................   Passed    0.17 sec
          Start 4432: agc_gcn_image_format
4421/8374 Test #4424: frame_capture_minimize_shard_2 ............................................................................................   Passed    1.56 sec
          Start 4433: agc_gcn_memory_decode
4422/8374 Test #4432: agc_gcn_image_format ......................................................................................................   Passed    0.17 sec
          Start 4434: agc_gcn_scalar_decode
4423/8374 Test #4422: frame_capture_minimize ....................................................................................................   Passed    1.85 sec
          Start 4435: agc_gcn_vintrp_decode
--
   2/8374 Test #4419: agc_formatted_buffer_once .................................................................................................***Failed    0.21 sec
formatted buffer once: 2 more formatted loads from a GPU-selected descriptor added 916 SPIR-V words to a 9128-word module

          Start 7785: guest_file_vector_large_writes
   3/8374 Test #4716: agc_shader_replay_requests ................................................................................................   Passed    0.17 sec
          Start   43: progress_prs
   4/8374 Test #3823: agc_driver_pm4_replay .....................................................................................................   Passed    0.44 sec
          Start  193: conventions_function_bodies_shard_3
   5/8374 Test #5150: guest_fios2 ...............................................................................................................   Passed    0.46 sec
          Start 7786: guest_file_vector_large_limits
   6/8374 Test  #193: conventions_function_bodies_shard_3 .......................................................................................   Passed   13.87 sec
          Start 4589: agc_pipeline_cache_mapped_stress
   7/8374 Test   #43: progress_prs ..............................................................................................................   Passed   15.53 sec
4666/8374 Test #4589: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   23.04 sec
          Start 4680: agc_shader_nested_snapshot_retry
4667/8374 Test #4678: agc_shader_descriptor_phis ................................................................................................   Passed    0.37 sec
          Start 4681: agc_shader_nested_sampler_snapshot_retry
4668/8374 Test #4679: agc_shader_registered_view_churn ..........................................................................................   Passed    0.29 sec
          Start 4682: agc_shader_nested_parent_scan_budget
4669/8374 Test #4682: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.23 sec
          Start 4683: agc_shader_table_keep
4670/8374 Test #4683: agc_shader_table_keep .....................................................................................................   Passed    0.17 sec
          Start 4684: agc_shader_table_snapshot_reuse
4671/8374 Test #4681: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.49 sec
          Start 4685: agc_shader_region_merge
4672/8374 Test #4680: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.76 sec
          Start 4686: agc_shader_table_snapshot_reuse_unmasked
4673/8374 Test #4684: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.24 sec
          Start 4687: agc_driver_image_table_vouched_lookups
4674/8374 Test #4687: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4688: agc_drive
```
