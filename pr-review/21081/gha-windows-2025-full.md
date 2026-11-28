# #21081 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45490598303
head 3afcb24d6c merged into main 8203ed4a84 as d7970bcd00; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 2200s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 6953; run 2: 99% tests passed, 2 tests failed out of 6953
failing on main too: guest_icu_utf_conversions
new failures: guest_videodec2_hevc_aliases

## failure output
```
4387/6953 Test #4292: guest_icu_utf_conversions .................................................................................................***Timeout  10.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 522 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4403: guest_job_manager_shutdown_running
4388/6953 Test #4403: guest_job_manager_shutdown_running ........................................................................................   Passed    0.14 sec
          Start 4404: guest_job_manager_shutdown_waiter
4389/6953 Test #4404: guest_job_manager_shutdown_waiter .........................................................................................   Passed    0.24 sec
          Start 4405: guest_job_manager_shutdown_queued
4390/6953 Test #4405: guest_job_manager_shutdown_queued .........................................................................................   Passed    0.23 sec
          Start 4406: guest_job_manager_shutdown_destroy
4391/6953 Test #4401: guest_job_manager_worker_count ............................................................................................   Passed    1.21 sec
          Start 4407: guest_job_manager_shutdown_partial
4392/6953 Test #4406: guest_job_manager_shutdown_destroy ........................................................................................   Passed    0.34 sec
          Start 4408: guest_job_manager_shutdown_cross_wait
4393/6953 Test #4407: guest_job_manager_shutdown_partial ........................................................................................   Passed    0.24 sec
          Start 4409: guest_job_manager_concurrent_wait
4394/6953 Test #4408: guest_job_manager_shutdown_cross_wait .....................................................................................   Passed    0.26 sec
          Start 4410: guest_job_manager_worker_spin_scale_0.1
4395/6953 Test #4409: guest_job_manager_concurrent_wait .........................................................................................   Passed    0.61 sec
          Start 4411: guest_job_manager_worker_spin_scale_10
4396/6953 Test #4398: guest_job_manager_worker_policy ...........................................................................................   Passed    2.97 sec
          Start 4412: jpeg_external_toolchain
4397/6953 Test #4402: guest_job_manager_worker_spin .............................................................................................   Passed    4.44 sec
          Start 4413: decoder_jpeg
4398/6953 Test #4413: decoder_jpeg ..............................................................................................................   Passed    0.02 sec
--
   4/6953 Test #4292: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 528 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start  233: rebase_verify
   5/6953 Test  #223: test_registration .........................................................................................................   Passed   21.61 sec
          Start  235: rebase_verify_shard_2
   6/6953 Test  #233: rebase_verify .............................................................................................................   Passed   21.17 sec
          Start   35: progress_prs
   7/6953 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   20.63 sec
          Start  234: rebase_verify_shard_1
   8/6953 Test   #35: progress_prs ..............................................................................................................   Passed   14.44 sec
          Start 2738: agc_driver_graphics
5948/6953 Test #5963: guest_videodec2_hevc_aliases ..............................................................................................***Failed    0.02 sec
[videodec2] decoder 1: codec=974921 max 64x40 (HEVC (High Efficiency Video Coding))
[videodec2] decoder 2: codec=974921 max 64x40 (HEVC (High Efficiency Video Coding))
videodec2 watch clear

          Start 5964: guest_videodec2_unimplemented
5949/6953 Test #5964: guest_videodec2_unimplemented .............................................................................................   Passed    0.02 sec
          Start 5965: guest_vision_manager
5950/6953 Test #5965: guest_vision_manager ......................................................................................................   Passed    0.02 sec
          Start 5966: guest_vna_internal
5951/6953 Test #5966: guest_vna_internal ........................................................................................................   Passed    0.02 sec
          Start 5967: guest_vna_websocket
5952/6953 Test #5967: guest_vna_websocket .......................................................................................................   Passed    0.02 sec
          Start 5968: guest_voice
5953/6953 Test #5968: guest_voice ...............................................................................................................   Passed    0.02 sec
          Start 5969: guest_voice_extras
5954/6
```
