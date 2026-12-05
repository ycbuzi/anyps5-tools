# #29076 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47546088820
head 117cd7e6f3 merged into main 048bd28f30 as c2ad2fee05; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 4212s, failed targets 0; run 1: bindless key tests passed; run 2: bindless key tests passed
failing on main too: none
new failures: agc_driver_bindless_table agc_driver_texture_service agc_driver_texture_service_backing agc_driver_texture_service_driver agc_driver_texture_service_one_dimensional_array agc_driver_texture_service_per_use_gain

## failure output
```
2959/7923 Test #2955: agc_driver_bindless_table .................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 530 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 2962: agc_driver_coherent_atomic_loads_enabled
2960/7923 Test #2956: agc_driver_bindless_flag_off ..............................................................................................***Skipped   0.06 sec
          Start 2963: agc_driver_color_write_mask_dynamic_unsuppressed
2961/7923 Test #2957: agc_driver_bindless_flag_on ...............................................................................................***Skipped   0.06 sec
          Start 2964: agc_driver_color_write_mask_dynamic_in_pipeline
2962/7923 Test #2962: agc_driver_coherent_atomic_loads_enabled ..................................................................................***Skipped   0.02 sec
          Start 2965: agc_driver_compute_user_data_calls_registered
2963/7923 Test #2963: agc_driver_color_write_mask_dynamic_unsuppressed ..........................................................................***Skipped   0.02 sec
2964/7923 Test #2964: agc_driver_color_write_mask_dynamic_in_pipeline ...........................................................................***Skipped   0.01 sec
          Start 2969: agc_driver_copied_writer_copy_draw_pipeline
          Start 2970: agc_driver_copied_writer_copy_plan_verify
2965/7923 Test #2965: agc_driver_compute_user_data_calls_registered .............................................................................***Skipped   0.02 sec
          Start 2971: agc_driver_copied_writer_label_order_drain
2966/7923 Test #2969: agc_driver_copied_writer_copy_draw_pipeline ...............................................................................***Skipped   0.02 sec
          Start 2972: agc_driver_copy_surface_bytes_no_alias
2967/7923 Test #2970: agc_driver_copied_writer_copy_plan_verify .................................................................................***Skipped   0.02 sec
          Start 2973: agc_driver_dcc_keys_rewrite_after_memo
2968/7923 Test #2971: agc_driver_copied_writer_label_order_drain ................................................................................***Skipped   0.02 sec
2969/7923 Test #2961: agc_driver_cmask_fast_clear ...............................................................................................***Skipped   0.07 sec
--
   1/7923 Test #2955: agc_driver_bindless_table .................................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 538 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 4092: agc_driver_texture_service_per_use_gain
   2/7923 Test #4087: agc_driver_texture_service ................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 534 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

4078/7923 Test #4087: agc_driver_texture_service ................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 528 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 4089: agc_driver_texture_service_driver
4079/7923 Test #4088: agc_driver_texture_service_backing ........................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 535 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 4090: agc_driver_tex
```
