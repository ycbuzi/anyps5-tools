# #22178 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47967658468
head d0ff6eaf6a merged into main 559774628b as 61c7dd63b6; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1218 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 128s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 17s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1218; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: test_script_registration

## failure output
```
2/1218 Test  #983: amd64_only_converter ......................................................................................................***Exception: SegFault  0.59 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start   49: progress_encoding
   3/1218 Test  #245: test_script_registration ..................................................................................................***Failed    0.68 sec
error: tools/tests/test_configure_seed.py runs only some of its test classes; never run: SelectionTests, RenderLineTests, WriteSeedTests
1 test script(s) leave test classes unrun: name each class in an add_test, or run the whole script

          Start  403: web_release
   4/1218 Test   #49: progress_encoding .........................................................................................................   Passed    4.29 sec
          Start  922: frame_replay_compare
   5/1218 Test  #942: shift_lowering ............................................................................................................   Passed    5.71 sec
          Start  472: symbolize_samples
   6/1218 Test  #403: web_release ...............................................................................................................   Passed    5.61 sec
          Start   14: shader_cache_runtime_sources
   7/1218 Test  #316: vulkan_validation_gate_commands ...........................................................................................   Passed    8.64 sec
          Start   20: shader_cache_runtime_sources_shard_6
   8/1218 Test  #922: frame_replay_compare ......................................................................................................   Passed    4.40 sec
          Start   15: shader_cache_runtime_sources_shard_1
   9/1218 Test   #14: shader_cache_runtime_sources ..............................................................................................   Passed    3.78 sec
          Start  578: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
  10/1218 Test  #472: symbolize_samples .........................................................................................................   Passed    4.57 sec
          Start   25: tools_frame_capture_minimize
  11/1218 Test   #20: shader_cache_runtime_sources_shard_6 ......................................................................................   Passed    4.28 sec
          Start   19: shader_cache_runtime_sources_shard_5
  12/1218 Test   #15: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed    3.79 sec
1218/1218 Test  #946: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.27 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 7 tests failed out of 1218

Label Time Summary:
relinker                 =   3.60 sec*proc (9 tests)
tls_function_coverage    =  13.61 sec*proc (34 tests)

Total Test time (real) = 127.65 sec

The following tests FAILED:
	245 - test_script_registration (Failed)
	946 - avx2_twin_lowering (ILLEGAL)
	947 - lane_split_lowering (ILLEGAL)
	948 - permute_lowering (ILLEGAL)
	949 - widen_broadcast_lowering (ILLEGAL)
	968 - red_zone_framer_execution (ILLEGAL)
	983 - amd64_only_converter (SEGFAULT)
Errors while running CTest
 218/1218 Test  #947: lane_split_lowering .......................................................................................................***Exception: Illegal  0.40 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  982: linux_load_pages
 219/1218 Test  #292: select_tests_LinkedDirectoryTests .........................................................................................   Passed    0.53 sec
          Start  952: relinker_conversion
 220/1218 Test  #856: check_compile_test_all_saved_temporary_modes_are_dropped_before_the_compiler_runs .........................................   Passed    0.65 sec
          Start 1152: input_preservation
 221/1218 Test  #982: linux_load_pages ..........................................................................................................   Passed    0.50 sec
          Start  263: sanitizer_report
 222/1218 Test  #868: check_compile_test_the_last_top_level_rsp_quoting_option_selects_the_tokenizer ............................................   Passed    0.68 sec
          Start  936: relinker_fuzz_seeds
 223/1218 Test  #952: relinker_conversion .......................................................................................................   Passed    0.59 sec
          Start   59: tools_catalog_json
 224/1218 Test #1152: input_preservation ........................................................................................................   Passed    0.74 sec
          Start  847: check_compile_test_invalid_commands_are_rejected_before_any_compiler_runs
 225/1218 Test  #263: sanitizer_report ..........................................................................................................   Passed    0.58 sec
          Start  270: check_main_sync_CheckMainSyncHistoryTests
 226/1218 Test   #59: tools_catalog_json ........................................................................................................   Passed    0.41 sec
          Start  913: tools_seed_check
 227/1218 Test  #936: relinker_fuzz_seeds .......................................................................................................   Passed    0.59 sec
          Start 1191: guest_empty_loads
 228/1218 Test  #847: check_compile_test_invalid_commands_are_rejected_before_any_compiler_runs .................................................   Passed    0.58 sec
          Start  252: tools_pe_inventory
 229/1218 Test  #913: tools_seed_check .......................................
```
