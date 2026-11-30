# #28176 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46506424808
head 26c97050e8 merged into main 76d0a4a7dc as 7c3afdbc9c; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1376s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7501; run 2: 99% tests passed, 3 tests failed out of 7501
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_driver_key_miss

## failure output
```
3083/7501 Test #3089: agc_driver_key_miss .......................................................................................................***Failed    0.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
equal keys were not comparable

          Start 3090: agc_driver_label_import_window_draw_pipeline
3084/7501 Test #3090: agc_driver_label_import_window_draw_pipeline ..............................................................................***Skipped   0.01 sec
          Start 3091: agc_driver_label_import_window_plan_verify
3085/7501 Test #3091: agc_driver_label_import_window_plan_verify ................................................................................***Skipped   0.01 sec
          Start 3092: agc_driver_label_ordered_flush_disabled
3086/7501 Test #3092: agc_driver_label_ordered_flush_disabled ...................................................................................***Skipped   0.01 sec
          Start 3093: agc_driver_label_ordered_flush_unimported
3087/7501 Test #3093: agc_driver_label_ordered_flush_unimported .................................................................................***Skipped   0.01 sec
          Start 3094: agc_driver_last_fragment_outputs_off
3088/7501 Test #3094: agc_driver_last_fragment_outputs_off ......................................................................................***Skipped   0.01 sec
          Start 3095: agc_driver_volume_mip_targets
3089/7501 Test #3095: agc_driver_volume_mip_targets .............................................................................................***Skipped   0.01 sec
          Start 3096: agc_driver_layered_volume_mesh
3090/7501 Test #3096: agc_driver_layered_volume_mesh ............................................................................................***Skipped   0.01 sec
          Start 3097: agc_driver_layered_volume_vertex
3091/7501 Test #3097: agc_driver_layered_volume_vertex ..........................................................................................***Skipped   0.01 sec
          Start 3098: agc_driver_layered_volume_vertex_no_gpl
3092/7501 Test #3098: agc_driver_layered_volume_vertex_no_gpl ...................................................................................***Skipped   0.01 sec
          Start 3099: agc_driver_volume_direct_readback
3093/7501 Test #3099: agc_driver_volume_direct_readback .........................................................................................***Skipped   0.01 sec
          Start 3100: agc_driver_lazy_resolved_abi_switch_set
--
   1/7501 Test #3089: agc_driver_key_miss .......................................................................................................***Failed    0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
equal keys were not comparable

          Start 4040: agc_shader_replay_requests
   2/7501 Test #4040: agc_shader_replay_requests ................................................................................................   Passed    0.07 sec
          Start 6937: guest_file_vector
   3/7501 Test #6382: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.38 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 491 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5800
1155/7501 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
check failed at line 192

          Start 1157: test_thread_local_destructors
1156/7501 Test #1138: guest_rudp_poll ...........................................................................................................   Passed    7.44 sec
          Start 1158: test_thread_local_destructors_shard_1
1157/7501 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    9.52 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7501 Test #1157: test_thread_local_destructors .............................................................................................   Passed   14.55 sec
          Start 1160: test_thread_l
```
