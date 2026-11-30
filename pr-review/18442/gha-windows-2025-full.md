# #18442 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46485389277
head ab33fddebc merged into main 76d0a4a7dc as 627e9584a2; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2064s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7496; run 2: 99% tests passed, 3 tests failed out of 7496
failing on main too: none
new failures: jsc_content_search_utilities
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress guest_pthread_mutex_contention

## failure output
```
4002/7496 Test #3932: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   17.70 sec
          Start 4014: agc_shader_frontend_pair_off
4003/7496 Test #4012: agc_shader_quad_mask_no_demote ............................................................................................   Passed    0.04 sec
          Start 4015: agc_shader_result_memo_budget
4004/7496 Test #4013: agc_shader_spanned_shuffle_memory .........................................................................................   Passed    0.03 sec
          Start 4016: agc_shader_result_memo_budget_threads
4005/7496 Test #4014: agc_shader_frontend_pair_off ..............................................................................................   Passed    0.04 sec
          Start 4017: agc_shader_result_memo_budget_masked
4006/7496 Test #4015: agc_shader_result_memo_budget .............................................................................................   Passed    0.04 sec
          Start 4018: agc_shader_result_memo_ways
4007/7496 Test #4016: agc_shader_result_memo_budget_threads .....................................................................................   Passed    0.04 sec
          Start 4019: agc_shader_result_memo_ways_masked
4008/7496 Test #4017: agc_shader_result_memo_budget_masked ......................................................................................   Passed    0.04 sec
          Start 4020: agc_shader_layout_pair
4009/7496 Test #4018: agc_shader_result_memo_ways ...............................................................................................   Passed    0.04 sec
          Start 4021: agc_shader_layout_pair_off
4010/7496 Test #4019: agc_shader_result_memo_ways_masked ........................................................................................   Passed    0.04 sec
          Start 4022: agc_shader_entry_lane_proof_budget
4011/7496 Test #4022: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.02 sec
          Start 4023: agc_shader_memory
4012/7496 Test #4020: agc_shader_layout_pair ....................................................................................................   Passed    0.08 sec
          Start 4024: agc_shader_memory_coherent_atomic_loads
4013/7496 Test #4021: agc_shader_layout_pair_off ................................................................................................   Passed    0.09 sec
          Start 4025: agc_shader_specialized_bda_abi_none
4014/7496 Test #4025: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.03 sec
          Start 4026: agc_shader_layer_specialization_release
--
  25/7496 Test #3932: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.27 sec

          Start  219: conventions_unknown_nids
  26/7496 Test   #49: import_audit ..............................................................................................................   Passed   15.56 sec
          Start 4356: guest_ces_mbc_module
  27/7496 Test  #213: conventions_git_errors ....................................................................................................   Passed   17.02 sec
          Start  384: release_package
  28/7496 Test  #219: conventions_unknown_nids ..................................................................................................   Passed   16.18 sec
          Start 4314: guest_avplayer
  29/7496 Test #4355: guest_ces_mbc .............................................................................................................   Passed   17.38 sec
          Start  227: test_registration_DisabledScriptRegistrationTests
  30/7496 Test #4356: guest_ces_mbc_module ......................................................................................................   Passed   16.42 sec
          Start  270: select_tests_SelectArgumentTests
6884/7496 Test #6762: guest_pthread_mutex_contention ............................................................................................   Passed   33.63 sec
          Start 6918: guest_system_flexible_memory
6885/7496 Test #6918: guest_system_flexible_memory ..............................................................................................   Passed    0.04 sec
          Start 6919: guest_page_table_stats
6886/7496 Test #6919: guest_page_table_stats ....................................................................................................   Passed    0.04 sec
          Start 6920: guest_mlock
6887/7496 Test #6920: guest_mlock ...............................................................................................................   Passed    0.05 sec
          Start 6921: guest_msync
6888/7496 Test #6921: guest_msync ...............................................................................................................   Passed    0.04 sec
          Start 6922: guest_kernel_madvise_flags
6889/7496 Test #6922: guest_kernel_madvise_flags ................................................................................................   Passed    0.04 sec
          Start 6923: guest_windows_directory_link_types
6890/7496 Test #6923: guest_windows_directory_link_types ........................................................................................   Passed    0.07 sec
          Start 6924: guest_directory_buffer
6891/7496 Test #6924: guest_directory_buffer ....................................................................................................   Passed    0.06 sec
          Start 6925: guest_directory_rewind
6892/7496 Test #6925: guest_directory_rewind ........................................................................................
```
