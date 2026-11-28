# #23242 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45210292313
head 480a1ab6cc merged into main be3ef30cb4 as 4cf868eb1d; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1925s, failed targets 0; run 1: 99% tests passed, 6 tests failed out of 6806; run 2: 99% tests passed, 4 tests failed out of 6806
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_shader_result_memo_ways agc_shader_result_memo_ways_masked
failed in one of the two runs only (not counted): guest_cpu_time_clocks guest_sleep_wake

## failure output
```
3588/6806 Test #3598: agc_shader_result_memo_ways ...............................................................................................***Failed    0.12 sec
result memo ways: the 17th result in one set did not evict the least recently used entry

          Start 3600: agc_shader_layout_pair
3589/6806 Test #3597: agc_shader_result_memo_budget_masked ......................................................................................   Passed    0.23 sec
          Start 3601: agc_shader_layout_pair_off
3590/6806 Test #3599: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.12 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3602: agc_shader_entry_lane_proof_budget
3591/6806 Test #3600: agc_shader_layout_pair ....................................................................................................   Passed    0.28 sec
          Start 3603: agc_shader_memory
3592/6806 Test #3602: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.23 sec
          Start 3604: agc_shader_memory_coherent_atomic_loads
3593/6806 Test #3601: agc_shader_layout_pair_off ................................................................................................   Passed    0.28 sec
          Start 3605: agc_shader_specialized_bda_abi_none
3594/6806 Test #3605: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.12 sec
          Start 3606: agc_shader_layer_specialization_release
3595/6806 Test #3606: agc_shader_layer_specialization_release ...................................................................................   Passed    0.23 sec
          Start 3607: agc_shader_mode_register
3596/6806 Test #3604: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.32 sec
          Start 3609: agc_shader_replay_tool
3597/6806 Test #3603: agc_shader_memory .........................................................................................................   Passed    1.34 sec
          Start 3610: agc_shared_write
3598/6806 Test #3610: agc_shared_write ..........................................................................................................   Passed    0.51 sec
          Start 3611: agc_shared_write_partial_collect
--
   1/6806 Test #3598: agc_shader_result_memo_ways ...............................................................................................***Failed    0.12 sec
result memo ways: the 17th result in one set did not evict the least recently used entry

          Start 6076: guest_sleep_wake
   2/6806 Test #3599: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.12 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 2963: agc_driver_pm4_replay
   3/6806 Test #5747: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.27 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 72740
3590/6806 Test #3599: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.12 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3602: agc_shader_entry_lane_proof_budget
3591/6806 Test #3600: agc_shader_layout_pair ....................................................................................................   Passed    0.28 sec
          Start 3603: agc_shader_memory
3592/6806 Test #3602: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.23 sec
          Start 3604: agc_shader_memory_coherent_atomic_loads
3593/6806 Test #3601: agc_shader_layout_pair_off ................................................................................................   Passed    0.28 sec
          Start 3605: agc_shader_specialized_bda_abi_none
3594/6806 Test #3605: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.12 sec
          Start 3606: agc_shader_layer_specialization_release
3595/6806 Test #3606: agc_shader_layer_specialization_release ...................................................................................   Passed    0.23 sec
          Start 3607: agc_shader_mode_register
3596/6806 Test #3604: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.32 sec
          Start 3609: agc_shader_replay_tool
3597/6806 Test #3603: agc_shader_memory .........................................................................................................   Passed    1.34 sec
          Start 3610: agc_shared_write
3598/6806 Test #3610: agc_shared_write ..........................................................................................................   Passed    0
```
