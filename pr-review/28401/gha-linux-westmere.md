# #28401 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47226226806
head f9d57efc08 merged into main 5ff6ec4365 as 92c4722756; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
70 of 1148 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 154s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 29s, failed targets 0; run 1: 99% tests passed, 8 tests failed out of 1148; run 2: rerun of run 1 failures: 0% tests passed, 8 tests failed out of 8
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: andn_lowering mulx_lowering

## failure output
```
3/1148 Test  #921: amd64_only_converter ......................................................................................................***Exception: SegFault  1.00 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  452: symbolize_samples
   4/1148 Test  #890: mulx_lowering .............................................................................................................***Exception: SegFault  4.99 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start   19: shader_cache_runtime_sources_shard_6
   5/1148 Test  #452: symbolize_samples .........................................................................................................   Passed    6.06 sec
          Start   13: shader_cache_runtime_sources
   6/1148 Test  #881: shift_lowering ............................................................................................................   Passed    8.68 sec
          Start  384: web_release
   7/1148 Test  #300: vulkan_validation_gate_commands ...........................................................................................   Passed    8.82 sec
          Start   18: shader_cache_runtime_sources_shard_5
   8/1148 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    3.69 sec
          Start   14: shader_cache_runtime_sources_shard_1
   9/1148 Test   #19: shader_cache_runtime_sources_shard_6 ......................................................................................   Passed    6.05 sec
          Start  535: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
  10/1148 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed    4.06 sec
          Start   53: annotation_symbols_ghidra
  11/1148 Test  #384: web_release ...............................................................................................................   Passed    5.74 sec
          Start  246: check_skips_device_policy
  12/1148 Test  #535: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output ................................   Passed    4.15 sec
          Start   16: shader_cache_runtime_sources_shard_3
  13/1148 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed    4.55 sec
          Start   15: shader_cache_runtime_sources_shard_2
   1/1148 Test  #878: andn_lowering .............................................................................................................***Exception: SegFault  0.71 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  881: shift_lowering
   2/1148 Test  #906: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.75 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  300: vulkan_validation_gate_commands
   3/1148 Test  #921: amd64_only_converter ......................................................................................................***Exception: SegFault  1.00 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  452: symbolize_samples
   4/1148 Test  #890: mulx_lowering .............................................................................................................***Exception: SegFault  4.99 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start   19: shader_cache_runtime_sources_shard_6
   5/1148 Test  #452: symbolize_samples .........................................................................................................   Passed    6.06 sec
          Start   13: shader_cache_runtime_sources
   6/1148 Test  #881: shift_lowering ............................................................................................................   Passed    8.68 sec
          Start  384: web_release
   7/1148 Test  #300: vulkan_validation_gate_commands ...........................................................................................   Passed    8.82 sec
          Start   18: shader_cache_runtime_sources_shard_5
   8/1148 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    3.69 sec
          Start   14: shader_cache_runtime_sources_shard_1
   9/1148 Test   #19: shader_cache_runtime_sources_shard_6 ......................................................................................   Passed    6.05 sec
          Start  535: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
1148/1148 Test  #885: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.45 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 8 tests failed out of 1148

Label Time Summary:
relinker                 =   4.52 sec*proc (9 tests)
tls_function_coverage    =  17.25 sec*proc (34 tests)

Total Test time (real) = 149.06 sec

The following tests FAILED:
	878 - andn_lowering (SEGFAULT)
	885 - avx2_twin_lowering (ILLEGAL)
	886 - lane_split_lowering (ILLEGAL)
	887 - permute_lowering (ILLEGAL)
	888 - widen_broadcast_lowering (ILLEGAL)
	890 - mulx_lowering (SEGFAULT)
	906 - red_zone_framer_execution (ILLEGAL)
	921 - amd64_only_converter (SEGFAULT)
Errors while running CTest
 177/1148 Test  #886: lane_split_lowering .......................................................................................................***Exception: Illegal  0.59 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

   
```
