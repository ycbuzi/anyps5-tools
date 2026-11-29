# #28176 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46216579603
head 8958f59204 merged into main d71093d47d as 09bcdba494; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1705s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7427; run 2: 99% tests passed, 3 tests failed out of 7427
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_driver_key_miss

## failure output
```
3064/7427 Test #3070: agc_driver_key_miss .......................................................................................................***Failed    0.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
equal keys were not comparable

          Start 3071: agc_driver_label_import_window_draw_pipeline
3065/7427 Test #3071: agc_driver_label_import_window_draw_pipeline ..............................................................................***Skipped   0.01 sec
          Start 3072: agc_driver_label_import_window_plan_verify
3066/7427 Test #3072: agc_driver_label_import_window_plan_verify ................................................................................***Skipped   0.01 sec
          Start 3073: agc_driver_label_ordered_flush_disabled
3067/7427 Test #3073: agc_driver_label_ordered_flush_disabled ...................................................................................***Skipped   0.01 sec
          Start 3074: agc_driver_label_ordered_flush_unimported
3068/7427 Test #3074: agc_driver_label_ordered_flush_unimported .................................................................................***Skipped   0.01 sec
          Start 3075: agc_driver_last_fragment_outputs_off
3069/7427 Test #3075: agc_driver_last_fragment_outputs_off ......................................................................................***Skipped   0.01 sec
          Start 3076: agc_driver_volume_mip_targets
3070/7427 Test #3076: agc_driver_volume_mip_targets .............................................................................................***Skipped   0.01 sec
          Start 3077: agc_driver_layered_volume_mesh
3071/7427 Test #3077: agc_driver_layered_volume_mesh ............................................................................................***Skipped   0.01 sec
          Start 3078: agc_driver_layered_volume_vertex
3072/7427 Test #3078: agc_driver_layered_volume_vertex ..........................................................................................***Skipped   0.01 sec
          Start 3079: agc_driver_layered_volume_vertex_no_gpl
3073/7427 Test #3079: agc_driver_layered_volume_vertex_no_gpl ...................................................................................***Skipped   0.01 sec
          Start 3080: agc_driver_volume_direct_readback
3074/7427 Test #3080: agc_driver_volume_direct_readback .........................................................................................***Skipped   0.01 sec
          Start 3081: agc_driver_lazy_resolved_abi_switch_set
--
   1/7427 Test #3070: agc_driver_key_miss .......................................................................................................***Failed    0.13 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
equal keys were not comparable

          Start 6863: guest_file_vector
   2/7427 Test #3981: agc_shader_replay_requests ................................................................................................   Passed    0.12 sec
          Start 4301: guest_ces_wide_module
   3/7427 Test #6309: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 2128
6292/7427 Test #6310: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 1872
    #0 0x00007ffe7cb91f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe7cb92125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffea0a2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffea090bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffea090cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff76959182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff76959de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffea325bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffea3292500 ntdll.dll+0x52500
    [rsp+0x
```
