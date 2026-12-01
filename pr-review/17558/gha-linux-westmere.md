# #17558 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46697286130
head 723ad905a2 merged into main 1891347284 as 8abb78b9a7; runner ubuntu24 20261122.23.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
70 of 1150 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 143s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 15s, failed targets 0; run 1: 99% tests passed, 8 tests failed out of 1150; run 2: rerun of run 1 failures: 0% tests passed, 8 tests failed out of 8
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: conventions_git_errors tool_script_modes

## failure output
```
3/1150 Test  #922: amd64_only_converter ......................................................................................................***Exception: SegFault  0.64 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  453: symbolize_samples
   4/1150 Test  #213: conventions_git_errors ....................................................................................................***Failed    3.49 sec
....F.
======================================================================
FAIL: test_top_level_python_shebangs_are_executable (__main__.ToolScriptModeTests.test_top_level_python_shebangs_are_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/tools/tests/test_check_conventions_git.py", line 180, in test_top_level_python_shebangs_are_executable
    self.assertEqual(mode, "100755", relative)
AssertionError: '100644' != '100755'
- 100644
+ 100755
 : tools/debug_nids.py

----------------------------------------------------------------------
Ran 6 tests in 3.368s

FAILED (failures=1)

          Start  385: web_release
   5/1150 Test  #453: symbolize_samples .........................................................................................................   Passed    5.29 sec
          Start  536: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
   6/1150 Test  #882: shift_lowering ............................................................................................................   Passed    6.50 sec
1150/1150 Test  #886: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.36 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 8 tests failed out of 1150

Label Time Summary:
relinker                 =   4.31 sec*proc (9 tests)
tls_function_coverage    =  17.09 sec*proc (34 tests)

Total Test time (real) = 140.26 sec

The following tests FAILED:
	213 - conventions_git_errors (Failed)
	456 - tool_script_modes (Failed)
	886 - avx2_twin_lowering (ILLEGAL)
	887 - lane_split_lowering (ILLEGAL)
	888 - permute_lowering (ILLEGAL)
	889 - widen_broadcast_lowering (ILLEGAL)
	907 - red_zone_framer_execution (ILLEGAL)
	922 - amd64_only_converter (SEGFAULT)
Errors while running CTest
   4/1150 Test  #213: conventions_git_errors ....................................................................................................***Failed    3.49 sec
....F.
======================================================================
FAIL: test_top_level_python_shebangs_are_executable (__main__.ToolScriptModeTests.test_top_level_python_shebangs_are_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/tools/tests/test_check_conventions_git.py", line 180, in test_top_level_python_shebangs_are_executable
    self.assertEqual(mode, "100755", relative)
AssertionError: '100644' != '100755'
- 100644
+ 100755
 : tools/debug_nids.py

----------------------------------------------------------------------
Ran 6 tests in 3.368s

FAILED (failures=1)

          Start  385: web_release
   5/1150 Test  #453: symbolize_samples .........................................................................................................   Passed    5.29 sec
          Start  536: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
   6/1150 Test  #882: shift_lowering ............................................................................................................   Passed    6.50 sec
          Start   13: shader_cache_runtime_sources
   7/1150 Test  #385: web_release ...............................................................................................................   Passed    5.64 sec
          Start   19: shader_cache_runtime_sources_shard_6
   8/1150 Test  #300: vulkan_validation_gate_commands ...........................................................................................   Passed    8.76 sec
 192/1150 Test  #887: lane_split_lowering .......................................................................................................***Exception: Illegal  0.40 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  747: check_compile_preprocessor
 193/1150 Test  #755: check_compile_test_every_configuration_is_checked_and_each_source_is_counted_once .........................................   Passed    0.82 sec
          Start  809: check_compile_test_the_last_top_level_rsp_quoting_option_selects_the_tokenizer
 194/1150 Test  #797: check_compile_test_all_saved_temporary_modes_are_dropped_before_the_compiler_runs .........................................   Passed    0.81 sec
          Start  208: conventions_wrapped_declarations_AbiAliasTests_test_unique_aliased_definition_and_unpatched_helpers_remain_valid
 195/1150 Test  #256: check_main_sync_CheckMainSyncPathTests ....................................................................................   Passed    0.93 sec
          Start  961: tls_function_coverage_register_loads
 196/1150 Test  #747: check_compile_preprocessor ................................................................................................   Passed    0.80 sec
          Start  202: conventions_wrapped_declarations_AbiAliasTests_test_local_abi_alias_cannot_hide_duplicates_in_either_library
 197/1150 Test  #809: check_compile_test_the_last_top_level_rsp_quoting_option_selects_the_tokenizer ............................................   Passed    0.80 sec
          Start  249: sanitizer_report
 198/1150 Test  #208: conventions_wrapped_declarations_AbiAliasTests_test_unique_aliased_definition_and_unpatched_helpers_remain_valid ..........   Passed    0.75 sec
      
```
