# #7173 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46622170918
head bcfb6265d7 merged into main 483b81fb5a as 5a625e67e1; runner ubuntu24 20261122.23.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
71 of 1149 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 99s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 12s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1149; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: adx_lowering

## failure output
```
1/1149 Test  #878: adx_lowering ..............................................................................................................***Exception: SegFault  0.30 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  882: shift_lowering
   2/1149 Test  #907: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.33 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  384: web_release
   3/1149 Test  #922: amd64_only_converter ......................................................................................................***Exception: SegFault  0.48 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  452: symbolize_samples
   4/1149 Test  #452: symbolize_samples .........................................................................................................   Passed    3.21 sec
          Start  233: build_eligibility
   5/1149 Test  #233: build_eligibility .........................................................................................................   Passed    0.08 sec
          Start  237: pr_intake_reopen
   6/1149 Test  #882: shift_lowering ............................................................................................................   Passed    3.48 sec
          Start  301: frame_capture_minimize_replay
   7/1149 Test  #237: pr_intake_reopen ..........................................................................................................   Passed    0.07 sec
          Start   13: shader_cache_runtime_sources
   8/1149 Test  #384: web_release ...............................................................................................................   Passed    5.49 sec
          Start   19: shader_cache_runtime_sources_shard_6
   9/1149 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    2.02 sec
          Start  535: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
  10/1149 Test  #301: frame_capture_minimize_replay .............................................................................................   Passed    3.48 sec
          Start   53: annotation_symbols_ghidra
   3/1149 Test  #922: amd64_only_converter ......................................................................................................***Exception: SegFault  0.48 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  452: symbolize_samples
   4/1149 Test  #452: symbolize_samples .........................................................................................................   Passed    3.21 sec
          Start  233: build_eligibility
   5/1149 Test  #233: build_eligibility .........................................................................................................   Passed    0.08 sec
          Start  237: pr_intake_reopen
   6/1149 Test  #882: shift_lowering ............................................................................................................   Passed    3.48 sec
          Start  301: frame_capture_minimize_replay
   7/1149 Test  #237: pr_intake_reopen ..........................................................................................................   Passed    0.07 sec
          Start   13: shader_cache_runtime_sources
   8/1149 Test  #384: web_release ...............................................................................................................   Passed    5.49 sec
          Start   19: shader_cache_runtime_sources_shard_6
   9/1149 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    2.02 sec
          Start  535: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
  10/1149 Test  #301: frame_capture_minimize_replay .............................................................................................   Passed    3.48 sec
          Start   53: annotation_symbols_ghidra
  11/1149 Test  #535: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output ................................   Passed    2.29 sec
          Start   14: shader_cache_runtime_sources_shard_1
  12/1149 Test   #19: shader_cache_runtime_sources_shard_6 ......................................................................................   Passed    2.42 sec
          Start  246: check_skips_device_policy
  13/1149 Test  #300: vulkan_validation_gate_commands ...........................................................................................   Passed    8.61 sec
          Start   18: shader_cache_runtime_sources_shard_5
  14/1149 Test   #53: annotation_symbols_ghidra .................................................................................................   Passed    2.74 sec
          Start  391: check_compile_modes_test_version_and_dry_run_modes_cannot_report_success
1149/1149 Test  #886: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.23 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 7 tests failed out of 1149

Label Time Summary:
relinker                 =   2.98 sec*proc (9 tests)
tls_function_coverage    =  11.73 sec*proc (34 tests)

Total Test time (real) =  98.49 sec

The following tests FAILED:
	878 - adx_lowering (SEGFAULT)
	886 - avx2_twin_lowering (ILLEGAL)
	887 - lane_split_lowering (ILLEGAL)
	888 - permute_lowering (ILLEGAL)
	889 - widen_broadcast_lowering (ILLEGAL)
	907 - red_zone_framer_execution (ILLEGAL)
	922 - amd64_only_converter (SEGFAULT)
Errors while running CTest
 194/1149 Test  #887: la
```
