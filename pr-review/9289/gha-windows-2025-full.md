# #9289 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48504524159
head df669b0e37 merged into main 3ab76575cd as 27bf2c2509; runner win25-vs2026 20261207.335.1; WinLibs GCC 15.2.0
build rc 0 in 736s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8403; run 2: 99% tests passed, 1 tests failed out of 8403
failing on main too: none
new failures: agc_recorder_batch_fences

## failure output
```
4637/8403 Test #4642: agc_recorder_batch_fences .................................................................................................***Failed    0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 517 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FAIL (fenced timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (fenced timeline): a fenced reap made 8 fence queries, not four
FAIL (no timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (no timeline): a fenced reap made 8 fence queries, not four
[gpu] timeline semaphore creation failed (Vulkan result -1); drains wait under the GPU mutex
4 recorder batch fence checks failed

          Start 4650: agc_runtime_switches_rotated
4638/8403 Test #4649: agc_runtime_switches_refused ..............................................................................................   Passed    0.01 sec
          Start 4651: agc_sample_bit_descriptor
4639/8403 Test #4650: agc_runtime_switches_rotated ..............................................................................................   Passed    0.01 sec
          Start 4652: agc_scalar_select_mask
4640/8403 Test #4651: agc_sample_bit_descriptor .................................................................................................   Passed    0.02 sec
          Start 4653: agc_screenshot
4641/8403 Test #4652: agc_scalar_select_mask ....................................................................................................   Passed    0.02 sec
          Start 4654: agc_screenshot_trigger
4642/8403 Test #4654: agc_screenshot_trigger ....................................................................................................   Passed    0.01 sec
          Start 4655: agc_structurizer
4643/8403 Test #4655: agc_structurizer ..........................................................................................................   Passed    0.72 sec
          Start 4656: agc_shader_control_flow
4644/8403 Test #4656: agc_shader_control_flow ...................................................................................................   Passed    0.25 sec
          Start 4657: agc_structurizer_intersection_off
4645/8403 Test #4657: agc_structurizer_intersection_off .........................................................................................   Passed    0.84 sec
--
   2/8403 Test #4642: agc_recorder_batch_fences .................................................................................................***Failed    0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FAIL (fenced timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (fenced timeline): a fenced reap made 8 fence queries, not four
FAIL (no timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (no timeline): a fenced reap made 8 fence queries, not four
[gpu] timeline semaphore creation failed (Vulkan result -1); drains wait under the GPU mutex
4 recorder batch fence checks failed

          Start   30: pr_overlap_tools
   3/8403 Test #3839: agc_driver_pm4_replay .....................................................................................................   Passed    0.23 sec
          Start   43: progress_prs
```
