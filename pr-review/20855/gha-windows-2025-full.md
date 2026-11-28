# #20855 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head 10897cb59c merged into main 21940f44a5 as 835acf736a; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1816s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6970; run 2: 99% tests passed, 1 tests failed out of 6970
failing on main too: none
new failures: guest_icu_utf_conversions

## failure output
```
4406/6970 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 533 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO

          Start 4422: jpeg_external_toolchain
4407/6970 Test #4412: guest_job_manager_worker_spin .............................................................................................   Passed    4.50 sec
          Start 4423: decoder_jpeg
4408/6970 Test #4423: decoder_jpeg ..............................................................................................................   Passed    0.03 sec
          Start 4424: guest_jpeg_dec_delete
4409/6970 Test #4424: guest_jpeg_dec_delete .....................................................................................................   Passed    0.03 sec
          Start 4425: guest_jpeg_dec_delete_stream
4410/6970 Test #4425: guest_jpeg_dec_delete_stream ..............................................................................................   Passed    0.02 sec
          Start 4426: guest_jpeg_dec_delete_nid
4411/6970 Test #4426: guest_jpeg_dec_delete_nid .................................................................................................   Passed    0.02 sec
          Start 4427: guest_jpeg_dec_delete_stream_nid
4412/6970 Test #4427: guest_jpeg_dec_delete_stream_nid ..........................................................................................   Passed    0.02 sec
          Start 4428: guest_jpeg_input_extent
4413/6970 Test #4428: guest_jpeg_input_extent ...................................................................................................   Passed    0.08 sec
          Start 4429: guest_jpeg_dec
4414/6970 Test #4429: guest_jpeg_dec ............................................................................................................   Passed    0.03 sec
          Start 4430: guest_jpeg_dec_input_control
4415/6970 Test #4430: guest_jpeg_dec_input_control ..............................................................................................   Passed    0.08 sec
          Start 4431: guest_jpeg_dec_y8
4416/6970 Test #4431: guest_jpeg_dec_y8 .........................................................................................................   Passed    0.03 sec
          Start 4432: guest_jpeg_encode_capacity
4417/6970 Test #4432: guest_jpeg_encode_capacity ................................................................................................   Passed    0.03 sec
--
   3/6970 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.02 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 532 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO

          Start 2743: agc_driver_graphics
   4/6970 Test #2732: agc_graphics_profile_draw .................................................................................................   Passed   38.62 sec
          Start  233: rebase_verify
   5/6970 Test #2743: agc_driver_graphics .......................................................................................................   Passed   38.16 sec
          Start  235: rebase_verify_shard_2
   6/6970 Test #3985: guest_ces_wide ............................................................................................................   Passed   63.42 sec
          Start  223: test_registration
   7/6970 Test #3986: guest_ces_wide_module .....................................................................................................   Passed   63.89 sec
          Start  234: rebase_verify_shard_1
```
