# #29548 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47848930759
head e77fa0404e merged into main 31a0bcaeac as 90839d6ecf; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1210 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 169s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 15s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1210; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: reloc_table_bounds

## failure output
```
3/1210 Test  #975: amd64_only_converter ......................................................................................................***Exception: SegFault  0.89 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  914: frame_replay_compare
   4/1210 Test   #47: progress_encoding .........................................................................................................   Passed    6.81 sec
          Start  466: symbolize_samples
   5/1210 Test  #914: frame_replay_compare ......................................................................................................   Passed    7.45 sec
          Start   19: shader_cache_runtime_sources_shard_6
   6/1210 Test  #310: vulkan_validation_gate_commands ...........................................................................................   Passed    8.80 sec
          Start  397: web_release
   7/1210 Test  #934: shift_lowering ............................................................................................................   Passed   10.41 sec
          Start   13: shader_cache_runtime_sources
   8/1210 Test   #19: shader_cache_runtime_sources_shard_6 ......................................................................................   Passed    5.37 sec
          Start   14: shader_cache_runtime_sources_shard_1
   9/1210 Test  #466: symbolize_samples .........................................................................................................   Passed    6.62 sec
          Start   18: shader_cache_runtime_sources_shard_5
  10/1210 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    3.77 sec
          Start  943: mulx_lowering
  11/1210 Test  #397: web_release ...............................................................................................................   Passed    5.80 sec
          Start  572: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
  12/1210 Test  #943: mulx_lowering .............................................................................................................   Passed    4.43 sec
          Start   24: tools_frame_capture_minimize
  13/1210 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed    5.43 sec
          Start   54: import_audit
  14/1210 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed    5.33 sec
          Start   59: annotation_symbols_ghidra
1210/1210 Test  #938: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.43 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 7 tests failed out of 1210

Label Time Summary:
relinker                 =   4.61 sec*proc (9 tests)
tls_function_coverage    =  17.55 sec*proc (34 tests)

Total Test time (real) = 167.56 sec

The following tests FAILED:
	938 - avx2_twin_lowering (ILLEGAL)
	939 - lane_split_lowering (ILLEGAL)
	940 - permute_lowering (ILLEGAL)
	941 - widen_broadcast_lowering (ILLEGAL)
	960 - red_zone_framer_execution (ILLEGAL)
	975 - amd64_only_converter (SEGFAULT)
	1205 - reloc_table_bounds (Failed)
Errors while running CTest
 175/1210 Test  #939: lane_split_lowering .......................................................................................................***Exception: Illegal  0.58 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  439: check_compile_modes_test_joined_definitions_before_preprocessing_modes_are_preserved
 176/1210 Test  #437: check_compile_modes_test_comment_output_mode_still_checks_syntax ..........................................................   Passed    1.08 sec
          Start  417: check_compile_modes_test_clang_serialized_diagnostics_do_not_overwrite_a_report
 177/1210 Test  #308: vulkan_validation_gate_attribution ........................................................................................   Passed    1.39 sec
          Start   38: progress_report
 178/1210 Test  #422: check_compile_modes_test_short_preprocessing_mode_reaches_syntax_errors ...................................................   Passed    1.06 sec
          Start  386: pr_overlap_branch_scan
 179/1210 Test  #439: check_compile_modes_test_joined_definitions_before_preprocessing_modes_are_preserved ......................................   Passed    1.11 sec
          Start  735: unwrap_self_UnwrapTest_test_phdr_mapping_other_load_bytes_preserves_input_and_output
 180/1210 Test  #417: check_compile_modes_test_clang_serialized_diagnostics_do_not_overwrite_a_report ...........................................   Passed    1.09 sec
          Start  525: trace_intervals_csv
 181/1210 Test   #38: progress_report ...........................................................................................................   Passed    1.00 sec
          Start  264: check_main_sync
 182/1210 Test  #386: pr_overlap_branch_scan ....................................................................................................   Passed    1.07 sec
          Start  406: check_compile_modes_test_clang_driver_only_and_hidden_queries_cannot_report_success
 183/1210 Test  #735: unwrap_self_UnwrapTest_test_phdr_mapping_other_load_bytes_preserves_input_and_output ......................................   Passed    0.96 sec
          Start  944: relinker_conversion
 184/1210 Test  #525: trace_intervals_csv .......................................................................................................   Passed    1.03 sec
          Start  197: conventions_function_bodies_shard_10
 185/1210 Test  #264: check_main_sync .........................................
```
