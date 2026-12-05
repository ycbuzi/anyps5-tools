# #29067 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47546088820
head 755756c49c merged into main 048bd28f30 as ba8408311e; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3461s, failed targets 0; run 1: bindless key tests passed; run 2: bindless key tests passed
failing on main too: none
new failures: agc_driver_bindless_table agc_driver_texture_service agc_driver_texture_service_driver agc_driver_texture_service_one_dimensional_array agc_driver_texture_service_per_use_gain
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
2955/7922 Test #2955: agc_driver_bindless_table .................................................................................................***Failed    0.07 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 528 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 2958: agc_driver_buffer_load_store_draw_pipeline
2956/7922 Test #2956: agc_driver_bindless_flag_off ..............................................................................................***Skipped   0.07 sec
2957/7922 Test #2957: agc_driver_bindless_flag_on ...............................................................................................***Skipped   0.06 sec
          Start 2959: agc_driver_buffer_load_store_plan_verify
          Start 2960: agc_driver_buffer_raw_record_tail_no_exact
2958/7922 Test #2958: agc_driver_buffer_load_store_draw_pipeline ................................................................................***Skipped   0.02 sec
2959/7922 Test #2959: agc_driver_buffer_load_store_plan_verify ..................................................................................***Skipped   0.01 sec
          Start 2961: agc_driver_cmask_fast_clear
          Start 2962: agc_driver_coherent_atomic_loads_enabled
2960/7922 Test #2960: agc_driver_buffer_raw_record_tail_no_exact ................................................................................***Skipped   0.02 sec
          Start 2963: agc_driver_color_write_mask_dynamic_unsuppressed
2961/7922 Test #2962: agc_driver_coherent_atomic_loads_enabled ..................................................................................***Skipped   0.01 sec
          Start 2964: agc_driver_color_write_mask_dynamic_in_pipeline
2962/7922 Test #2963: agc_driver_color_write_mask_dynamic_unsuppressed ..........................................................................***Skipped   0.01 sec
          Start 2965: agc_driver_compute_user_data_calls_registered
2963/7922 Test #2964: agc_driver_color_write_mask_dynamic_in_pipeline ...........................................................................***Skipped   0.01 sec
          Start 2969: agc_driver_copied_writer_copy_draw_pipeline
2964/7922 Test #2965: agc_driver_compute_user_data_calls_registered .............................................................................***Skipped   0.01 sec
          Start 2970: agc_driver_copied_writer_copy_plan_verify
--
   1/7922 Test #2955: agc_driver_bindless_table .................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 537 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 4092: agc_driver_texture_service_one_dimensional_array
   2/7922 Test #4087: agc_driver_texture_service ................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 517 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

4078/7922 Test #4087: agc_driver_texture_service ................................................................................................***Failed    0.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 547 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 4089: agc_driver_texture_service_flag_off
4079/7922 Test #4088: agc_driver_texture_service_driver .........................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 535 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 4090: agc_driver_texture_service_flag_on
4080/7922 Test #4089: agc_driver_texture_service_flag_off ...................................................
```
