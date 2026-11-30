# #18430 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46485389277
head 215cd2bca1 merged into main 76d0a4a7dc as 585f4a16f8; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2048s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7494; run 2: 99% tests passed, 1 tests failed out of 7494
failing on main too: none
new failures: jsc_content_search_utilities

## failure output
```
4837/7494 Test #4856: jsc_content_search_utilities ..............................................................................................Exit code 0xc0000374***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 542 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4857: jsc_api_bridge_text
4838/7494 Test #4857: jsc_api_bridge_text .......................................................................................................   Passed    0.04 sec
          Start 4858: jsc_wtf_threading
4839/7494 Test #4858: jsc_wtf_threading .........................................................................................................   Passed    0.04 sec
          Start 4859: jsc_wtf_log_always
4840/7494 Test #4859: jsc_wtf_log_always ........................................................................................................   Passed    0.04 sec
          Start 4860: jsc_wtf_log_always_stderr
4841/7494 Test #4860: jsc_wtf_log_always_stderr .................................................................................................   Passed    0.03 sec
          Start 4861: jsc_wtf_logger
4842/7494 Test #4861: jsc_wtf_logger ............................................................................................................   Passed    0.04 sec
          Start 4862: jsc_sanitize_stack
4843/7494 Test #4862: jsc_sanitize_stack ........................................................................................................   Passed    0.04 sec
          Start 4863: jsc_array_buffer_contents
4844/7494 Test #4863: jsc_array_buffer_contents .................................................................................................   Passed    0.05 sec
          Start 4864: guest_json_legacy_self
4845/7494 Test #4864: guest_json_legacy_self ....................................................................................................   Passed    0.05 sec
          Start 4865: guest_json_modern_termination_healthy
4846/7494 Test #4865: guest_json_modern_termination_healthy .....................................................................................   Passed    0.04 sec
          Start 4866: guest_json_modern_termination_exception_before_1
4847/7494 Test #4866: guest_json_modern_termination_exception_before_1 ..........................................................................   Passed    0.03 sec
          Start 4867: guest_json_modern_termination_exception_after_1
4848/7494 Test #4811: guest_job_manager_worker_spin_scale_0.1 ...................................................................................   Passed    4.45 sec
--
   2/7494 Test #4856: jsc_content_search_utilities ..............................................................................................Exit code 0xc0000374***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 544 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4347: guest_ces_unicode
   3/7494 Test #3263: agc_driver_pm4_replay .....................................................................................................   Passed    0.43 sec
          Start 4348: guest_ces_unicode_module
   4/7494 Test #4347: guest_ces_unicode .........................................................................................................   Passed   69.02 sec
          Start 6930: guest_file_vector
   5/7494 Test #4348: guest_ces_unicode_module ..................................................................................................   Passed   69.09 sec
          Start 2917: agc_graphics_profile_draw
   6/7494 Test #4352: guest_ces_wide_module .....................................................................................................   Passed   79.14 sec
          Start 2928: agc_driver_graphics
```
