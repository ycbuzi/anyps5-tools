# #29583 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48025992681
head fd0d523a52 merged into main af61cab999 as 4fd140028c; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3146s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8230; run 2: 99% tests passed, 1 tests failed out of 8230
failing on main too: none
new failures: agc_pipeline_cache_mapped_stress

## failure output
```
4570/8230 Test #4498: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.69 sec

          Start 4583: agc_shader_image_limits_refusals
4571/8230 Test #4583: agc_shader_image_limits_refusals ..........................................................................................   Passed    0.05 sec
          Start 4584: agc_shader_srt_read_patching
4572/8230 Test #4584: agc_shader_srt_read_patching ..............................................................................................   Passed    0.02 sec
          Start 4585: agc_shader_descriptor_phis
4573/8230 Test #4581: agc_shader_image_limits_table .............................................................................................   Passed    0.73 sec
          Start 4586: agc_shader_registered_view_churn
4574/8230 Test #4586: agc_shader_registered_view_churn ..........................................................................................   Passed    0.06 sec
          Start 4587: agc_shader_nested_snapshot_retry
4575/8230 Test #4585: agc_shader_descriptor_phis ................................................................................................   Passed    0.26 sec
          Start 4588: agc_shader_nested_sampler_snapshot_retry
4576/8230 Test #4582: agc_shader_image_limits_mixed .............................................................................................   Passed    0.71 sec
          Start 4589: agc_shader_nested_parent_scan_budget
4577/8230 Test #4589: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.08 sec
          Start 4590: agc_shader_table_keep
4578/8230 Test #4590: agc_shader_table_keep .....................................................................................................   Passed    0.02 sec
          Start 4591: agc_shader_table_snapshot_reuse
4579/8230 Test #4588: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.34 sec
          Start 4592: agc_shader_region_merge
4580/8230 Test #4591: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.06 sec
          Start 4593: agc_shader_table_snapshot_reuse_unmasked
4581/8230 Test #4593: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.06 sec
          Start 4594: agc_driver_image_table_vouched_lookups
4582/8230 Test #4594: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
--
   3/8230 Test #4498: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  26.13 sec

          Start  202: performance_bisect
   4/8230 Test  #192: conventions_function_bodies_shard_3 .......................................................................................   Passed   27.40 sec
          Start  233: conventions_debt_fragments
   5/8230 Test   #43: progress_prs ..............................................................................................................   Passed   31.85 sec
          Start   30: pr_overlap_tools
   6/8230 Test #7646: guest_file_vector .........................................................................................................   Passed   41.63 sec
          Start  251: rebase_verify
   7/8230 Test  #233: conventions_debt_fragments ................................................................................................   Passed   24.65 sec
          Start   36: progress_history
   8/8230 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   21.00 sec
          Start  253: rebase_verify_shard_2
```
