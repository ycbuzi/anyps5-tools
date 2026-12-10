# #9289 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48504524159
head df669b0e37 merged into main 3ab76575cd as 225919754a; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 766s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8403; run 2: 99% tests passed, 2 tests failed out of 8403
failing on main too: none
new failures: agc_recorder_batch_fences
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
4634/8403 Test #4642: agc_recorder_batch_fences .................................................................................................***Failed    0.27 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FAIL (fenced timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (fenced timeline): a fenced reap made 8 fence queries, not four
FAIL (no timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (no timeline): a fenced reap made 8 fence queries, not four
[gpu] timeline semaphore creation failed (Vulkan result -1); drains wait under the GPU mutex
4 recorder batch fence checks failed

          Start 4647: agc_relocation_runs
4635/8403 Test #4646: agc_reference_storage .....................................................................................................   Passed    0.11 sec
          Start 4648: agc_runtime_switches
4636/8403 Test #4645: agc_redundant_value_elimination ...........................................................................................   Passed    0.17 sec
          Start 4649: agc_runtime_switches_refused
4637/8403 Test #4647: agc_relocation_runs .......................................................................................................   Passed    0.17 sec
          Start 4650: agc_runtime_switches_rotated
4638/8403 Test #4648: agc_runtime_switches ......................................................................................................   Passed    0.12 sec
          Start 4651: agc_sample_bit_descriptor
4639/8403 Test #4649: agc_runtime_switches_refused ..............................................................................................   Passed    0.17 sec
          Start 4652: agc_scalar_select_mask
4640/8403 Test #4651: agc_sample_bit_descriptor .................................................................................................   Passed    0.12 sec
          Start 4653: agc_screenshot
4641/8403 Test #4650: agc_runtime_switches_rotated ..............................................................................................   Passed    0.17 sec
          Start 4654: agc_screenshot_trigger
4642/8403 Test #4652: agc_scalar_select_mask ....................................................................................................   Passed    0.16 sec
--
   2/8403 Test #4642: agc_recorder_batch_fences .................................................................................................***Failed    0.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FAIL (fenced timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (fenced timeline): a fenced reap made 8 fence queries, not four
FAIL (no timeline): a fenced reap made 0 timeline reads and 9 fence queries, not five
FAIL (no timeline): a fenced reap made 8 fence queries, not four
[gpu] timeline semaphore creation failed (Vulkan result -1); drains wait under the GPU mutex
4 recorder batch fence checks failed

          Start 7811: guest_file_vector_large_limits
   3/8403 Test #3839: agc_driver_pm4_replay .....................................................................................................   Passed    0.47 sec
          Start   43: progress_prs
7942/8403 Test #7964: guest_webrtc_thread .......................................................................................................   Passed    1.68 sec
          Start 7979: guest_webrtc_codec_specific_info_destructor
7943/8403 Test #7978: guest_webrtc_codec_specific_info_default ..................................................................................   Passed    0.12 sec
          Start 7980: guest_webrtc_fast_int_to_buffer
7944/8403 Test #7979: guest_webrtc_codec_specific_info_destructor ...............................................................................   Passed    0.14 sec
          Start 7981: guest_webrtc_video_frame_dimensions
7945/8403 Test #7980: guest_webrtc_fast_int_to_buffer ...........................................................................................   Passed    0.14 sec
          Start 7982: guest_webrtc_time
7946/8403 Test #7981: guest_webrtc_video_frame_dimensions .......................................................................................   Passed    0.13 sec
          Start 7983: guest_webrtc_thread_manager
7947/8403 Test #7982: guest_webrtc_time .........................................................................................................   Passed    0.17 sec
          Start 7984: guest_webrtc_current_thread_id
7948/8403 Test #7983: guest_webrtc_thread_manager ...............................................................................................   Passed    0.13 sec
          Start 7985: guest_webrtc_exp_filter
7949/8403 Test #7984: guest_webrtc_current_thread_id ............................................................................................   Passed    0.19 sec
          Start 7986: guest_webrtc_copy_on_write_buffer
7950/8403 Test #7985: guest_webrtc_exp_filter ...................................................................................................   Passed    0.19 sec
  
```
