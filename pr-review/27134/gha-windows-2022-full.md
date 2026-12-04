# #27134 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47288746963
head 7ce15c5533 merged into main 6d99b6a9f2 as 9124233b7c; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2683s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7617; run 2: 99% tests passed, 3 tests failed out of 7617
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_socket_host_write_sceNetRecvmsg_tcp
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4172/7617 Test #4003: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.14 sec

          Start 4188: ray_tracing_miss
4173/7617 Test #4187: pixel_ancillary ...........................................................................................................   Passed    0.07 sec
          Start 4189: scalar_bitcount64
4174/7617 Test #4185: ir_dump_memory ............................................................................................................   Passed    0.10 sec
          Start 4190: scalar_call
4175/7617 Test #4188: ray_tracing_miss ..........................................................................................................   Passed    0.09 sec
          Start 4191: scalar_saveexec
4176/7617 Test #4189: scalar_bitcount64 .........................................................................................................   Passed    0.17 sec
          Start 4192: scalar_scratch_load
4177/7617 Test #4190: scalar_call ...............................................................................................................   Passed    0.19 sec
          Start 4193: scalar_swappc
4178/7617 Test #4191: scalar_saveexec ...........................................................................................................   Passed    0.18 sec
          Start 4194: shader_buffer_address
4179/7617 Test #4192: scalar_scratch_load .......................................................................................................   Passed    0.18 sec
          Start 4195: shader_operand_types
4180/7617 Test #4194: shader_buffer_address .....................................................................................................   Passed    0.10 sec
          Start 4196: texture_format_lookup
4181/7617 Test #4193: scalar_swappc .............................................................................................................   Passed    0.18 sec
          Start 4197: vector_compare_const
4182/7617 Test #4197: vector_compare_const ......................................................................................................   Passed    0.09 sec
          Start 4198: vector_compare_i16_u16
4183/7617 Test #4196: texture_format_lookup .....................................................................................................   Passed    0.12 sec
          Start 4199: vector_constant_factor_tininess
4184/7617 Test #4195: shader_operand_types ......................................................................................................   Passed    0.18 sec
--
   6/7617 Test #4003: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   14.73 sec
          Start 4432: guest_ces_unicode
   7/7617 Test #4436: guest_ces_wide ............................................................................................................   Passed   38.81 sec
          Start 4433: guest_ces_unicode_module
   8/7617 Test #4437: guest_ces_wide_module .....................................................................................................   Passed   39.91 sec
          Start 2968: agc_graphics_profile_draw
   9/7617 Test #7048: guest_file_vector .........................................................................................................   Passed   42.52 sec
          Start 2979: agc_driver_graphics
  10/7617 Test #4432: guest_ces_unicode .........................................................................................................   Passed   38.04 sec
          Start 6878: guest_pthread_mutex_contention
  11/7617 Test #2968: agc_graphics_profile_draw .................................................................................................   Passed   31.36 sec
          Start  177: conventions_function_bodies
  12/7617 Test #2979: agc_driver_graphics .......................................................................................................   Passed   31.25 sec
5945/7617 Test #5962: guest_socket_host_write_sceNetRecvmsg_tcp .................................................................................***Failed    0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
read-only receive name fails with EFAULT

          Start 5965: net_empty_stream_recv_peek
5946/7617 Test #5963: net_empty_stream_recv_empty ...............................................................................................   Passed    0.17 sec
          Start 5966: net_empty_stream_recv_nonblocking
5947/7617 Test #5964: net_empty_stream_recv_dontwait ............................................................................................   Passed    0.16 sec
          Start 5967: net_empty_stream_recv_queued
5948/7617 Test #5967: net_empty_stream_recv_queued ..............................................................................................   Passed    0.12 sec
          Start 5968: net_empty_stream_recv_nullbuf
5949/7617 Test #5965: net_empty_stream_recv_peek ................................................................................................   Passed    0.18 sec
          Start 5969: net_empty_stream_recv_errors
5950/7617 Test #5947: guest_refused_connect .....................................................................................................   Passed    1.21 sec
          Start 5970: net_empty_stream_recv_datagram
5951/7617 Test #5966: net_empty_stream_recv_nonblocking ............
```
