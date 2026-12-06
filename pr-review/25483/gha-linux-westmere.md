# #25483 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47593772401
head 119879308f merged into main d89e8c4fb4 as f6429c6942; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1172 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 102s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 24s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1172; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: relinker_game_patch

## failure output
```
3/1172 Test  #939: amd64_only_converter ......................................................................................................***Exception: SegFault  0.46 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  460: symbolize_samples
   4/1172 Test  #460: symbolize_samples .........................................................................................................   Passed    3.14 sec
          Start  308: frame_capture_minimize_replay
   5/1172 Test  #899: shift_lowering ............................................................................................................   Passed    3.61 sec
          Start   13: shader_cache_runtime_sources
   6/1172 Test  #391: web_release ...............................................................................................................   Passed    5.45 sec
          Start   19: shader_cache_runtime_sources_shard_6
   7/1172 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    2.03 sec
          Start  549: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
   8/1172 Test  #308: frame_capture_minimize_replay .............................................................................................   Passed    3.47 sec
          Start   59: annotation_symbols_ghidra
   9/1172 Test   #19: shader_cache_runtime_sources_shard_6 ......................................................................................   Passed    2.10 sec
          Start   18: shader_cache_runtime_sources_shard_5
  10/1172 Test  #549: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output ................................   Passed    2.47 sec
          Start   14: shader_cache_runtime_sources_shard_1
  11/1172 Test  #307: vulkan_validation_gate_commands ...........................................................................................   Passed    8.59 sec
          Start   24: tools_frame_capture_minimize
  12/1172 Test   #59: annotation_symbols_ghidra .................................................................................................   Passed    2.71 sec
          Start  253: check_skips_device_policy
  13/1172 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed    2.89 sec
          Start  220: conventions_git_errors
  14/1172 Test   #24: tools_frame_capture_minimize ..............................................................................................   Passed    2.75 sec
          Start  761: conventions_pr_template_shard_2
1172/1172 Test  #903: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.27 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 7 tests failed out of 1172

Label Time Summary:
relinker                 =   3.02 sec*proc (9 tests)
tls_function_coverage    =  11.83 sec*proc (34 tests)

Total Test time (real) = 100.49 sec

The following tests FAILED:
	903 - avx2_twin_lowering (ILLEGAL)
	904 - lane_split_lowering (ILLEGAL)
	905 - permute_lowering (ILLEGAL)
	906 - widen_broadcast_lowering (ILLEGAL)
	911 - relinker_game_patch (Failed)
	924 - red_zone_framer_execution (ILLEGAL)
	939 - amd64_only_converter (SEGFAULT)
Errors while running CTest
 201/1172 Test  #904: lane_split_lowering .......................................................................................................***Exception: Illegal  0.27 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  209: conventions_wrapped_declarations_AbiAliasTests_test_local_abi_alias_cannot_hide_duplicates_in_either_library
 202/1172 Test  #441: check_compile_modes_test_forwarded_preprocessor_actions_are_rejected ......................................................   Passed    0.59 sec
          Start  909: relinker_conversion
 203/1172 Test  #215: conventions_wrapped_declarations_AbiAliasTests_test_unique_aliased_definition_and_unpatched_helpers_remain_valid ..........   Passed    0.57 sec
          Start  964: guest_relative_section_symbols
 204/1172 Test  #981: tls_function_coverage_register_loads ......................................................................................   Passed    0.60 sec
          Start  538: trace_digest_TraceDigestTests_test_cli_rejects_invalid_summary_windows
 205/1172 Test  #209: conventions_wrapped_declarations_AbiAliasTests_test_local_abi_alias_cannot_hide_duplicates_in_either_library ..............   Passed    0.52 sec
          Start  263: check_main_sync_CheckMainSyncPathTests
 206/1172 Test  #909: relinker_conversion .......................................................................................................   Passed    0.49 sec
          Start 1093: guest_unused_import_dependencies
 207/1172 Test  #964: guest_relative_section_symbols ............................................................................................   Passed    0.31 sec
          Start 1038: linux_trace_imports
 208/1172 Test  #538: trace_digest_TraceDigestTests_test_cli_rejects_invalid_summary_windows ....................................................   Passed    0.48 sec
          Start  803: check_compile_test_invalid_commands_are_rejected_before_any_compiler_runs
 209/1172 Test  #263: check_main_sync_CheckMainSyncPathTests ....................................................................................   Passed    0.50 sec
          Start  462: conventions_bom_shebang
 210/1172 Test #1093: guest_unused_import_dependencies ..........................................................................................   Passed    0.50 sec
          Start  439: check_compile_modes_test_clang_end_of_options_preserves_mode_named_inputs
```
