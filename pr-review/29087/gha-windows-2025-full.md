# #29087 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47514225910
head 2d0f2dad38 merged into main 6a4552660b as 39b2ac6d30; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1715s, failed targets 0; run 1: bindless key tests passed; run 2: bindless key tests passed
failing on main too: none
new failures: agc_driver_bindless_table agc_driver_texture_service agc_driver_texture_service_driver agc_driver_texture_service_one_dimensional_array agc_driver_texture_service_per_use_gain

## failure output
```
2755/7712 Test #2751: agc_driver_bindless_table .................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 533 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

2756/7712 Test #2752: agc_driver_bindless_flag_off ..............................................................................................***Skipped   0.05 sec
          Start 2758: agc_driver_coherent_atomic_loads_enabled
          Start 2759: agc_driver_color_write_mask_dynamic_unsuppressed
2757/7712 Test #2753: agc_driver_bindless_flag_on ...............................................................................................***Skipped   0.06 sec
2758/7712 Test #2758: agc_driver_coherent_atomic_loads_enabled ..................................................................................***Skipped   0.01 sec
          Start 2760: agc_driver_color_write_mask_dynamic_in_pipeline
          Start 2761: agc_driver_compute_user_data_calls_registered
2759/7712 Test #2759: agc_driver_color_write_mask_dynamic_unsuppressed ..........................................................................***Skipped   0.02 sec
          Start 2765: agc_driver_copied_writer_copy_draw_pipeline
2760/7712 Test #2760: agc_driver_color_write_mask_dynamic_in_pipeline ...........................................................................***Skipped   0.01 sec
          Start 2766: agc_driver_copied_writer_copy_plan_verify
2761/7712 Test #2761: agc_driver_compute_user_data_calls_registered .............................................................................***Skipped   0.02 sec
          Start 2767: agc_driver_copied_writer_label_order_drain
2762/7712 Test #2765: agc_driver_copied_writer_copy_draw_pipeline ...............................................................................***Skipped   0.02 sec
          Start 2768: agc_driver_copy_surface_bytes_no_alias
2763/7712 Test #2766: agc_driver_copied_writer_copy_plan_verify .................................................................................***Skipped   0.02 sec
          Start 2769: agc_driver_dcc_keys_rewrite_after_memo
2764/7712 Test #2767: agc_driver_copied_writer_label_order_drain ................................................................................***Skipped   0.02 sec
2765/7712 Test #2757: agc_driver_cmask_fast_clear ...............................................................................................***Skipped   0.06 sec
--
   1/7712 Test #2751: agc_driver_bindless_table .................................................................................................***Failed    0.07 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 549 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3888: agc_driver_texture_service_one_dimensional_array
   2/7712 Test #3883: agc_driver_texture_service ................................................................................................***Failed    0.07 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 532 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

3874/7712 Test #3883: agc_driver_texture_service ................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 531 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3885: agc_driver_texture_service_flag_off
3875/7712 Test #3884: agc_driver_texture_service_driver .........................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 532 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3886: agc
```
