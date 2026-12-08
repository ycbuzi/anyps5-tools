# #27809 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47967658468
head 7d403ce182 merged into main 559774628b as c79b0d6872; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1215 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 112s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 27s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1215; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: executable_tls_relocations

## failure output
```
2/1215 Test  #980: amd64_only_converter ......................................................................................................***Exception: SegFault  0.47 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  400: web_release
   3/1215 Test #1065: executable_tls_relocations ................................................................................................***Failed    0.62 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 501, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start   49: progress_encoding
   4/1215 Test   #49: progress_encoding .........................................................................................................   Passed    3.76 sec
          Start  469: symbolize_samples
   5/1215 Test  #939: shift_lowering ............................................................................................................   Passed    4.50 sec
          Start  919: frame_replay_compare
   6/1215 Test  #400: web_release ...............................................................................................................   Passed    5.49 sec
          Start  314: frame_capture_minimize_replay
   7/1215 Test  #469: symbolize_samples .........................................................................................................   Passed    3.52 sec
          Start  575: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
   8/1215 Test  #919: frame_replay_compare ......................................................................................................   Passed    3.50 sec
          Start   20: shader_cache_runtime_sources_shard_6
1215/1215 Test  #943: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.24 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 7 tests failed out of 1215

Label Time Summary:
relinker                 =   3.11 sec*proc (9 tests)
tls_function_coverage    =  12.15 sec*proc (34 tests)

Total Test time (real) = 111.37 sec

The following tests FAILED:
	943 - avx2_twin_lowering (ILLEGAL)
	944 - lane_split_lowering (ILLEGAL)
	945 - permute_lowering (ILLEGAL)
	946 - widen_broadcast_lowering (ILLEGAL)
	965 - red_zone_framer_execution (ILLEGAL)
	980 - amd64_only_converter (SEGFAULT)
	1065 - executable_tls_relocations (Failed)
Errors while running CTest
   3/1215 Test #1065: executable_tls_relocations ................................................................................................***Failed    0.62 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 501, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start   49: progress_encoding
   4/1215 Test   #49: progress_encoding .........................................................................................................   Passed    3.76 sec
          Start  469: symbolize_samples
   5/1215 Test  #939: shift_lowering ............................................................................................................   Passed    4.50 sec
          Start  919: frame_replay_compare
   6/1215 Test  #400: web_release ...............................................................................................................   Passed    5.49 sec
          Start  314: frame_capture_minimize_replay
   7/1215 Test  #469: symbolize_samples .........................................................................................................   Passed    3.52 sec
          Start  575: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
   8/1215 Test  #919: frame_replay_compare ......................................................................................................   Passed    3.50 sec
          Start   20: shader_cache_runtime_sources_shard_6
   9/1215 Test  #313: vulkan_validation_gate_commands ...........................................................................................   Passed    8.60 sec
          Start   14: shader_cache_runtime_sources
  10/1215 Test  #314: frame_capture_minimize_replay .............................................................................................   Passed    3.63 sec
          Start   15: shader_cache_runtime_sources_shard_1
 263/1215 Test  #944: lane_split_lowering .......................................................................................................***Exception: Illegal  0.28 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  838: check_compile_test_invalid_compilation_databases_are_rejected_without_a_t
```
