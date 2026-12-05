# #12910 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47523352264
head 1372b5ece4 merged into main 39c6857a2c as e7127b87d6; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
70 of 1168 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 94s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 1 in 92s, failed targets 1; run 1: 99% tests passed, 9 tests failed out of 1168; run 2: rerun of run 1 failures: 0% tests passed, 9 tests failed out of 9
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: function_symbol_roots_rejected leb128_bounds unwind_record_bounds

## build errors
```
FAILED: [code=1] core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o 
ccache /usr/bin/g++ -DAPS5_ENABLE_TIMING_LOG=0 -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/domain/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/elfpatcher/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/codegen/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/io/include -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=/home/runner/work/AnyPS5/AnyPS5/= -MD -MT core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o -MF core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o.d -o core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o -c /home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp
/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp: In function ‘int main()’:
/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:1137:35: error: redeclaration of ‘std::vector<unsigned char> validLsdaBytes’
 1137 |         std::vector<std::uint8_t> validLsdaBytes(0x400, 0);
      |                                   ^~~~~~~~~~~~~~
/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:523:14: note: ‘std::vector<unsigned char> validLsdaBytes’ previously declared here
  523 |         auto validLsdaBytes = Fixture();
      |              ^~~~~~~~~~~~~~
```

## failure output
```
5/1168 Test  #935: amd64_only_converter ......................................................................................................***Exception: SegFault  0.43 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  457: symbolize_samples
   6/1168 Test  #895: shift_lowering ............................................................................................................   Passed    2.92 sec
          Start  306: frame_capture_minimize_replay
   7/1168 Test  #457: symbolize_samples .........................................................................................................   Passed    2.97 sec
          Start   13: shader_cache_runtime_sources
   8/1168 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    1.85 sec
          Start   19: shader_cache_runtime_sources_shard_6
   9/1168 Test  #389: web_release ...............................................................................................................   Passed    5.41 sec
          Start  546: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
  10/1168 Test  #306: frame_capture_minimize_replay .............................................................................................   Passed    3.39 sec
          Start   14: shader_cache_runtime_sources_shard_1
  11/1168 Test   #19: shader_cache_runtime_sources_shard_6 ......................................................................................   Passed    2.24 sec
          Start   18: shader_cache_runtime_sources_shard_5
  12/1168 Test  #546: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output ................................   Passed    2.09 sec
          Start   23: tools_frame_capture_minimize
  13/1168 Test  #305: vulkan_validation_gate_commands ...........................................................................................   Passed    8.56 sec
          Start   57: annotation_symbols_ghidra
  14/1168 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed    2.51 sec
          Start  232: test_registration_DisabledScriptRegistrationTests
  15/1168 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed    2.54 sec
          Start  251: check_skips_device_policy
  16/1168 Test   #23: tools_frame_capture_minimize ..............................................................................................   Passed    2.53 sec
          Start   16: shader_cache_runtime_sources_shard_3
1168/1168 Test  #899: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.24 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 9 tests failed out of 1168

Label Time Summary:
relinker                 =   2.80 sec*proc (9 tests)
tls_function_coverage    =  10.72 sec*proc (34 tests)

Total Test time (real) =  93.21 sec

The following tests FAILED:
	899 - avx2_twin_lowering (ILLEGAL)
	900 - lane_split_lowering (ILLEGAL)
	901 - permute_lowering (ILLEGAL)
	902 - widen_broadcast_lowering (ILLEGAL)
	920 - red_zone_framer_execution (ILLEGAL)
	935 - amd64_only_converter (SEGFAULT)
	974 - function_symbol_roots_rejected (Failed)
	1150 - unwind_record_bounds (Failed)
	1151 - leb128_bounds (Failed)
Errors while running CTest
   3/1168 Test  #974: function_symbol_roots_rejected ............................................................................................***Failed    0.21 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_function_symbol_roots.py", line 363, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_function_symbol_roots.py", line 356, in main
    rejected_cases(relinker, work)
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_function_symbol_roots.py", line 339, in rejected_cases
    assert run.returncode == 2 and diagnostic in run.stderr, (name, target, run.returncode, run.stderr)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: ('oversized-fde', 'windows', 2, 'FAIL: Strict filter: FDE function range outside text segment (offset 0x910)\nInput: /home/runner/work/AnyPS5/AnyPS5/build/core/relinker/test-temp/anyps5-function-symbol-roots-8ufr6asg/oversized-fde-windows-roots/input.elf\n')

          Start  389: web_release
   4/1168 Test  #920: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.42 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  895: shift_lowering
   5/1168 Test  #935: amd64_only_converter ......................................................................................................***Exception: SegFault  0.43 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  457: symbolize_samples
   6/1168 Test  #895: shift_lowering ............................................................................................................   Passed    2.92 sec
          Start  306: frame_capture_minimize_replay
   7/1168 Test  #457: symbolize_samples .........................................................................................................   Passed    2.97 sec
          Start   13: shader_cache_runtime_sources
   8/1168 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    1.85 sec
          Start   19: shader_cache_runtime_sources_shard_6
 232/1168 Test  #900: lane
```
