# #28176 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46506424808
head 26c97050e8 merged into main 76d0a4a7dc as 5f8c656de0; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 1777s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7501; run 2: 99% tests passed, 1 tests failed out of 7501
failing on main too: none
new failures: agc_driver_key_miss

## failure output
```
3083/7501 Test #3089: agc_driver_key_miss .......................................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 540 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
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
   2/7501 Test #3089: agc_driver_key_miss .......................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 546 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
equal keys were not comparable

          Start 4357: guest_ces_unicode_module
   3/7501 Test #3271: agc_driver_pm4_replay .....................................................................................................   Passed    0.42 sec
          Start 4356: guest_ces_unicode
   4/7501 Test #4357: guest_ces_unicode_module ..................................................................................................   Passed   68.22 sec
          Start 6937: guest_file_vector
   5/7501 Test #4356: guest_ces_unicode .........................................................................................................   Passed   68.09 sec
          Start 2935: agc_driver_graphics
   6/7501 Test #4361: guest_ces_wide_module .....................................................................................................   Passed   78.47 sec
```
