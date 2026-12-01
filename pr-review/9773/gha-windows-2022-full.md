# #9773 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46540284995
head f934c4b2c5 merged into main 93d64f2d1e as c38af72fb7; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 880s, failed targets 0; run 1: 99% tests passed, 67 tests failed out of 7493; run 2: 99% tests passed, 69 tests failed out of 7493
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress guest_semaphore_handoff

## failure output
```
3996/7493 Test #3933: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   15.64 sec
          Start 4008: agc_shader_table_snapshot_reuse_unmasked
3997/7493 Test #4007: agc_shader_region_merge ...................................................................................................   Passed    0.18 sec
          Start 4009: agc_driver_image_table_vouched_lookups
3998/7493 Test #4006: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.22 sec
          Start 4010: agc_driver_image_table_vouch_queued_draws
3999/7493 Test #4009: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4011: agc_shader_type_zero_image_materialization
4000/7493 Test #4010: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.01 sec
          Start 4012: agc_shader_frontend_pair
4001/7493 Test #4008: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.24 sec
          Start 4013: agc_shader_quad_mask_no_demote
4002/7493 Test #4012: agc_shader_frontend_pair ..................................................................................................   Passed    0.10 sec
          Start 4014: agc_shader_spanned_shuffle_memory
4003/7493 Test #4011: agc_shader_type_zero_image_materialization ................................................................................   Passed    0.20 sec
          Start 4015: agc_shader_frontend_pair_off
4004/7493 Test #4014: agc_shader_spanned_shuffle_memory .........................................................................................   Passed    0.10 sec
          Start 4016: agc_shader_result_memo_budget
4005/7493 Test #4013: agc_shader_quad_mask_no_demote ............................................................................................   Passed    0.20 sec
          Start 4017: agc_shader_result_memo_budget_threads
4006/7493 Test #4015: agc_shader_frontend_pair_off ..............................................................................................   Passed    0.10 sec
          Start 4018: agc_shader_result_memo_budget_masked
4007/7493 Test #4016: agc_shader_result_memo_budget .............................................................................................   Passed    0.18 sec
          Start 4019: agc_shader_result_memo_ways
4008/7493 Test #4017: agc_shader_result_memo_budget_threads .....................................................................................   Passed    0.19 sec
          Start 4020: agc_shader_result_memo_ways_masked
--
  86/7493 Test #3933: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.04 sec

          Start  188: conventions_function_bodies_shard_11
  87/7493 Test  #878: test_executable_manifests .................................................................................................   Passed   12.04 sec
          Start 6651: guest_sandbox_certificate_race
  88/7493 Test  #221: conventions_debt_fragments ................................................................................................   Passed   16.52 sec
          Start  379: pr_overlap_merge_bases
  89/7493 Test  #367: pr_overlap_exports ........................................................................................................   Passed   15.93 sec
          Start  864: title_run
  90/7493 Test #6651: guest_sandbox_certificate_race ............................................................................................   Passed   14.06 sec
          Start 6795: guest_raise_exception
  91/7493 Test  #188: conventions_function_bodies_shard_11 ......................................................................................   Passed   21.36 sec
          Start  487: conventions_body_bom
6735/7493 Test #6755: guest_semaphore_handoff ...................................................................................................   Passed    4.36 sec
          Start 6760: guest_sync_wakeups
6736/7493 Test #6717: guest_nanosleep_timer_self_test ...........................................................................................   Passed    7.27 sec
          Start 6761: guest_sem_canceled_wake
6737/7493 Test #6761: guest_sem_canceled_wake ...................................................................................................   Passed    0.19 sec
          Start 6762: guest_sem_canceled_wake_coarse
6738/7493 Test #6762: guest_sem_canceled_wake_coarse ............................................................................................   Passed    0.18 sec
          Start 6763: guest_pthread_rwlock
6739/7493 Test #6760: guest_sync_wakeups ........................................................................................................   Passed    0.60 sec
          Start 6764: guest_rwlock_retire
6740/7493 Test #6764: guest_rwlock_retire .......................................................................................................   Passed    0.28 sec
          Start 6765: guest_kernel_rwlockattr_settype
6741/7493 Test #6765: guest_kernel_rwlockattr_settype ...........................................................................................   Passed    0.10 sec
          Start 6766: guest_pthread_join_self
6742/7493 Test #6766: guest_pthread_join_self ...................................................................................................   Passed    0.16 sec
          Start 6767: guest_pthread_second_join
6743/7493 Test #6767: guest_pthread_second_join ....................................................
```
