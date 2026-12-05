# #29084 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47514225910
head 938ee26cae merged into main 6a4552660b as 7300897f84; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1415s, failed targets 0; run 1: bindless key tests passed; run 2: bindless key tests passed
failing on main too: none
new failures: agc_driver_bindless_table agc_driver_texture_service agc_driver_texture_service_driver agc_driver_texture_service_one_dimensional_array agc_driver_texture_service_pending_producer agc_driver_texture_service_per_use_gain

## failure output
```
2751/7712 Test #2751: agc_driver_bindless_table .................................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 520 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 2754: agc_driver_buffer_load_store_draw_pipeline
2752/7712 Test #2752: agc_driver_bindless_flag_off ..............................................................................................***Skipped   0.05 sec
          Start 2755: agc_driver_buffer_load_store_plan_verify
2753/7712 Test #2753: agc_driver_bindless_flag_on ...............................................................................................***Skipped   0.05 sec
          Start 2756: agc_driver_buffer_raw_record_tail_no_exact
2754/7712 Test #2754: agc_driver_buffer_load_store_draw_pipeline ................................................................................***Skipped   0.01 sec
          Start 2757: agc_driver_cmask_fast_clear
2755/7712 Test #2755: agc_driver_buffer_load_store_plan_verify ..................................................................................***Skipped   0.02 sec
          Start 2758: agc_driver_coherent_atomic_loads_enabled
2756/7712 Test #2756: agc_driver_buffer_raw_record_tail_no_exact ................................................................................***Skipped   0.02 sec
          Start 2759: agc_driver_color_write_mask_dynamic_unsuppressed
2757/7712 Test #2758: agc_driver_coherent_atomic_loads_enabled ..................................................................................***Skipped   0.02 sec
          Start 2760: agc_driver_color_write_mask_dynamic_in_pipeline
2758/7712 Test #2759: agc_driver_color_write_mask_dynamic_unsuppressed ..........................................................................***Skipped   0.02 sec
          Start 2761: agc_driver_compute_user_data_calls_registered
2759/7712 Test #2760: agc_driver_color_write_mask_dynamic_in_pipeline ...........................................................................***Skipped   0.01 sec
          Start 2765: agc_driver_copied_writer_copy_draw_pipeline
2760/7712 Test #2761: agc_driver_compute_user_data_calls_registered .............................................................................***Skipped   0.01 sec
          Start 2766: agc_driver_copied_writer_copy_plan_verify
--
   1/7712 Test #2751: agc_driver_bindless_table .................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 510 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3887: agc_driver_texture_service_one_dimensional_array
   2/7712 Test #3883: agc_driver_texture_service_driver .........................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 523 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

3873/7712 Test #3882: agc_driver_texture_service ................................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 522 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3884: agc_driver_texture_service_flag_off
3874/7712 Test #3883: agc_driver_texture_service_driver .........................................................................................***Failed    0.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 534 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3885: agc_driver_texture_service_flag_on
3875/7712 Test #3884: agc_driver_texture_service_flag_off .....................
```
