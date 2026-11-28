# #26988 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head 80a648e477 merged into main 21940f44a5 as 96cae56a64; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1470s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6969; run 2: 99% tests passed, 1 tests failed out of 6969
failing on main too: none
new failures: guest_icu_utf_conversions

## failure output
```
4404/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4420: guest_job_manager_worker_spin_scale_0.1
4405/6969 Test #4418: guest_job_manager_shutdown_cross_wait .....................................................................................   Passed    0.27 sec
          Start 4421: guest_job_manager_worker_spin_scale_10
4406/6969 Test #4419: guest_job_manager_concurrent_wait .........................................................................................   Passed    0.61 sec
          Start 4422: jpeg_external_toolchain
4407/6969 Test #4412: guest_job_manager_worker_spin .............................................................................................   Passed    4.41 sec
          Start 4423: decoder_jpeg
4408/6969 Test #4423: decoder_jpeg ..............................................................................................................   Passed    0.02 sec
          Start 4424: guest_jpeg_dec_delete
4409/6969 Test #4424: guest_jpeg_dec_delete .....................................................................................................   Passed    0.02 sec
          Start 4425: guest_jpeg_dec_delete_stream
4410/6969 Test #4425: guest_jpeg_dec_delete_stream ..............................................................................................   Passed    0.01 sec
          Start 4426: guest_jpeg_dec_delete_nid
4411/6969 Test #4426: guest_jpeg_dec_delete_nid .................................................................................................   Passed    0.02 sec
          Start 4427: guest_jpeg_dec_delete_stream_nid
4412/6969 Test #4427: guest_jpeg_dec_delete_stream_nid ..........................................................................................   Passed    0.01 sec
          Start 4428: guest_jpeg_input_extent
4413/6969 Test #4428: guest_jpeg_input_extent ...................................................................................................   Passed    0.05 sec
          Start 4429: guest_jpeg_dec
4414/6969 Test #4429: guest_jpeg_dec ............................................................................................................   Passed    0.02 sec
          Start 4430: guest_jpeg_dec_input_control
4415/6969 Test #4430: guest_jpeg_dec_input_control ..............................................................................................   Passed    0.07 sec
--
   3/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 541 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start  223: test_registration
   4/6969 Test  #233: rebase_verify .............................................................................................................   Passed   23.18 sec
          Start  235: rebase_verify_shard_2
   5/6969 Test  #223: test_registration .........................................................................................................   Passed   23.16 sec
          Start 2732: agc_graphics_profile_draw
   6/6969 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   22.56 sec
          Start  350: agc_test_split
   7/6969 Test #3986: guest_ces_wide_module .....................................................................................................   Passed   57.71 sec
          Start   35: progress_prs
```
