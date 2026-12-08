# #27809 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47942549656
head 7d403ce182 merged into main e8dd4e0d22 as d3d4acea6b; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1213 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 112s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 113s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1213; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: executable_tls_relocations

## failure output
```
2/1213 Test  #978: amd64_only_converter ......................................................................................................***Exception: SegFault  0.48 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  398: web_release
   3/1213 Test #1063: executable_tls_relocations ................................................................................................***Failed    0.49 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 501, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start   48: progress_encoding
   4/1213 Test   #48: progress_encoding .........................................................................................................   Passed    3.71 sec
          Start  467: symbolize_samples
   5/1213 Test  #937: shift_lowering ............................................................................................................   Passed    4.57 sec
          Start  917: frame_replay_compare
   6/1213 Test  #398: web_release ...............................................................................................................   Passed    5.51 sec
          Start  244: build_eligibility
   7/1213 Test  #244: build_eligibility .........................................................................................................   Passed    0.09 sec
          Start  312: frame_capture_minimize_replay
   8/1213 Test  #467: symbolize_samples .........................................................................................................   Passed    3.42 sec
          Start   14: shader_cache_runtime_sources
1213/1213 Test  #941: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.24 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 7 tests failed out of 1213

Label Time Summary:
relinker                 =   3.14 sec*proc (9 tests)
tls_function_coverage    =  12.30 sec*proc (34 tests)

Total Test time (real) = 110.83 sec

The following tests FAILED:
	941 - avx2_twin_lowering (ILLEGAL)
	942 - lane_split_lowering (ILLEGAL)
	943 - permute_lowering (ILLEGAL)
	944 - widen_broadcast_lowering (ILLEGAL)
	963 - red_zone_framer_execution (ILLEGAL)
	978 - amd64_only_converter (SEGFAULT)
	1063 - executable_tls_relocations (Failed)
Errors while running CTest
   3/1213 Test #1063: executable_tls_relocations ................................................................................................***Failed    0.49 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 501, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start   48: progress_encoding
   4/1213 Test   #48: progress_encoding .........................................................................................................   Passed    3.71 sec
          Start  467: symbolize_samples
   5/1213 Test  #937: shift_lowering ............................................................................................................   Passed    4.57 sec
          Start  917: frame_replay_compare
   6/1213 Test  #398: web_release ...............................................................................................................   Passed    5.51 sec
          Start  244: build_eligibility
   7/1213 Test  #244: build_eligibility .........................................................................................................   Passed    0.09 sec
          Start  312: frame_capture_minimize_replay
   8/1213 Test  #467: symbolize_samples .........................................................................................................   Passed    3.42 sec
          Start   14: shader_cache_runtime_sources
   9/1213 Test  #311: vulkan_validation_gate_commands ...........................................................................................   Passed    8.56 sec
          Start   20: shader_cache_runtime_sources_shard_6
  10/1213 Test  #917: frame_replay_compare ......................................................................................................   Passed    3.55 sec
          Start  573: trace_digest_TraceDigestTests_test_cli_rejects_invalid_event_fields_without_partial_output
 205/1213 Test  #942: lane_split_lowering .......................................................................................................***Exception: Illegal  0.29 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  909: tools_cmake_fuzzer_sanitizers
 206/1213 Test  #863: check_compile_test_the_last_top_level_rsp_quoting_option_selects_the_tokenizer ..........................................
```
