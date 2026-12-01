# #7088 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46622170918
head f4155ddf07 merged into main 483b81fb5a as 458da63a61; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 645s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7496; run 2: 99% tests passed, 2 tests failed out of 7496
failing on main too: none
new failures: guest_kqueue
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4047/7496 Test #3936: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   17.97 sec
          Start 4063: agc_unit_flags_allocation_failure_empty
4048/7496 Test #4063: agc_unit_flags_allocation_failure_empty ...................................................................................   Passed    0.02 sec
          Start 4064: agc_unit_flags_allocation_failure_populated
4049/7496 Test #4064: agc_unit_flags_allocation_failure_populated ...............................................................................   Passed    0.01 sec
          Start 4065: agc_validate_program
4050/7496 Test #4065: agc_validate_program ......................................................................................................   Passed    0.03 sec
          Start 4066: agc_vector_window
4051/7496 Test #4062: agc_trace_file_append .....................................................................................................   Passed    0.30 sec
          Start 4067: agc_vector_window_stage_inputs
4052/7496 Test #4067: agc_vector_window_stage_inputs ............................................................................................   Passed    0.02 sec
          Start 4068: agc_vendor_dump
4053/7496 Test #4066: agc_vector_window .........................................................................................................   Passed    0.08 sec
          Start 4069: agc_vertex_barrier
4054/7496 Test #4069: agc_vertex_barrier ........................................................................................................   Passed    0.03 sec
          Start 4070: agc_vertex_input
4055/7496 Test #4068: agc_vendor_dump ...........................................................................................................   Passed    0.06 sec
          Start 4071: agc_vertex_input_validation
4056/7496 Test #4071: agc_vertex_input_validation ...............................................................................................   Passed    0.13 sec
          Start 4072: agc_vertex_layer_export
4057/7496 Test #4072: agc_vertex_layer_export ...................................................................................................   Passed    0.02 sec
          Start 4073: agc_vop1_control_decode
4058/7496 Test #4073: agc_vop1_control_decode ...................................................................................................   Passed    0.02 sec
          Start 4074: agc_vop1_sdwa_move_decode
4059/7496 Test #4074: agc_vop1_sdwa_move_decode .................................................................................................   Passed    0.02 sec
          Start 4075: agc_vop2_encoding_decode
--
  20/7496 Test #3936: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.03 sec

          Start  379: pr_overlap_merge_bases
  21/7496 Test   #49: import_audit ..............................................................................................................   Passed   13.60 sec
          Start 4318: guest_avplayer
  22/7496 Test  #360: agc_test_split ............................................................................................................   Passed   18.21 sec
          Start  382: pr_overlap_names
  23/7496 Test  #367: pr_overlap_exports ........................................................................................................   Passed   17.71 sec
          Start  219: conventions_unknown_nids
  24/7496 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   13.53 sec
          Start  384: release_package
  25/7496 Test  #382: pr_overlap_names ..........................................................................................................   Passed   11.94 sec
          Start 6798: guest_raise_exception
6882/7496 Test #6889: guest_kqueue ..............................................................................................................Exit code 0xc0000409***Exception:   8.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 523 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-kqueue-procdesc-file-122264-1888693772300 flags=0x202 nativeFlags=0x8102 mode=0644
[src/Open.cpp:484 sceKernelOpen] path=anyps5-kqueue-procdesc-directory-122264-1888694858200 flags=0x20000 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/random flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
kqueue check failed at core/libs/tests/GuestKqueue.cpp:1110
FATAL: abort() (SIGABRT) on thread 122268
    #0 0x00007fff8e521f18 libc.prx+0x41f18
    #1 0x00007fff8e7105c1 libc.prx+0x2305c1
    #2 0x0000000000dff5a0
  stack return address candidates:
    [rsp+0x8] 0x00007fff8e522125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff8e522110 libc.prx+0x42110
    [rsp+0x38] 0x00007fffbb1819a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007fffbb164ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff62f961b48 guest_kqueue_tests.exe+0x1b48
    [rsp+0x128] 0x00007ff62f963303 guest_kqueue_tests.exe+0x3303
    [rsp+0x1d8] 0x00007ff62f97c460 guest_kqueue_tests.exe+0x1c460
    [rsp+0x3c8] 0x00007ff62f97fabb guest_kqueu
```
