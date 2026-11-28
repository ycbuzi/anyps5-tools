# #26987 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head 37fac0288b merged into main 21940f44a5 as 5bb423150c; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1455s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6969; run 2: 99% tests passed, 1 tests failed out of 6969
failing on main too: none
new failures: guest_icu_utf_conversions

## failure output
```
4401/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4417: guest_job_manager_shutdown_partial
4402/6969 Test #4416: guest_job_manager_shutdown_destroy ........................................................................................   Passed    0.23 sec
          Start 4418: guest_job_manager_shutdown_cross_wait
4403/6969 Test #4417: guest_job_manager_shutdown_partial ........................................................................................   Passed    0.23 sec
          Start 4419: guest_job_manager_concurrent_wait
4404/6969 Test #4408: guest_job_manager_worker_policy ...........................................................................................   Passed    2.84 sec
          Start 4420: guest_job_manager_worker_spin_scale_0.1
4405/6969 Test #4418: guest_job_manager_shutdown_cross_wait .....................................................................................   Passed    0.26 sec
          Start 4421: guest_job_manager_worker_spin_scale_10
4406/6969 Test #4419: guest_job_manager_concurrent_wait .........................................................................................   Passed    0.60 sec
          Start 4422: jpeg_external_toolchain
4407/6969 Test #4412: guest_job_manager_worker_spin .............................................................................................   Passed    4.39 sec
          Start 4423: decoder_jpeg
4408/6969 Test #4423: decoder_jpeg ..............................................................................................................   Passed    0.02 sec
          Start 4424: guest_jpeg_dec_delete
4409/6969 Test #4424: guest_jpeg_dec_delete .....................................................................................................   Passed    0.02 sec
          Start 4425: guest_jpeg_dec_delete_stream
4410/6969 Test #4425: guest_jpeg_dec_delete_stream ..............................................................................................   Passed    0.01 sec
          Start 4426: guest_jpeg_dec_delete_nid
4411/6969 Test #4426: guest_jpeg_dec_delete_nid .................................................................................................   Passed    0.01 sec
          Start 4427: guest_jpeg_dec_delete_stream_nid
4412/6969 Test #4427: guest_jpeg_dec_delete_stream_nid ..........................................................................................   Passed    0.01 sec
--
   3/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 536 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start  235: rebase_verify_shard_2
   4/6969 Test  #223: test_registration .........................................................................................................   Passed   20.94 sec
          Start 2732: agc_graphics_profile_draw
   5/6969 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   20.52 sec
          Start 2743: agc_driver_graphics
   6/6969 Test #2732: agc_graphics_profile_draw .................................................................................................   Passed   29.20 sec
          Start  233: rebase_verify
   7/6969 Test #3985: guest_ces_wide ............................................................................................................   Passed   58.50 sec
          Start  234: rebase_verify_shard_1
```
