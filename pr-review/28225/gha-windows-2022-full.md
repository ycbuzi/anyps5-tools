# #28225 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46254108751
head 23aef14aaa merged into main 55106ef002 as d485278c86; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1240s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7444; run 2: 99% tests passed, 4 tests failed out of 7444
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_app_archive_present
failed in one of the two runs only (not counted): guest_cpu_time_clocks guest_kernel_sys_ksem

## failure output
```
1281/7444 Test #1280: guest_app_archive_present .................................................................................................***Failed    0.13 sec
access for writing to an archived file did not throw

          Start 1283: guest_app_archive_invalid
1282/7444 Test #1273: guest_memrchr_blocks ......................................................................................................   Passed    0.89 sec
          Start 1284: guest_array_callbacks
1283/7444 Test #1281: guest_app_archive_absent ..................................................................................................   Passed    0.23 sec
          Start 1285: guest_strncmp_boundary
1284/7444 Test #1284: guest_array_callbacks .....................................................................................................   Passed    0.12 sec
          Start 1286: guest_dynamic_cast
1285/7444 Test #1282: guest_app_archive_damaged .................................................................................................   Passed    0.23 sec
          Start 1287: windows_guest_main_stack_failure
1286/7444 Test #1283: guest_app_archive_invalid .................................................................................................   Passed    0.23 sec
          Start 1288: windows_guest_main_stack
1287/7444 Test #1287: windows_guest_main_stack_failure ..........................................................................................   Passed    0.12 sec
          Start 1289: windows_guest_main_stack_entry
1288/7444 Test #1285: guest_strncmp_boundary ....................................................................................................   Passed    0.23 sec
          Start 1290: guest_time_conversion
1289/7444 Test #1286: guest_dynamic_cast ........................................................................................................   Passed    0.23 sec
          Start 1291: guest_timespec_get
1290/7444 Test #1288: windows_guest_main_stack ..................................................................................................   Passed    0.24 sec
          Start 1292: guest_mktime
1291/7444 Test #1291: guest_timespec_get ........................................................................................................   Passed    0.12 sec
          Start 1293: guest_strcpy_extent
1292/7444 Test #1293: guest_strcpy_extent .......................................................................................................   Passed    0.26 sec
          Start 1294: guest_time_return
--
   1/7444 Test #1280: guest_app_archive_present .................................................................................................***Failed    0.13 sec
access for writing to an archived file did not throw

          Start 3998: agc_shader_replay_requests
   2/7444 Test #3998: agc_shader_replay_requests ................................................................................................   Passed    0.10 sec
          Start 4318: guest_ces_wide_module
   3/7444 Test #6326: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.33 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 118436
    #0 0x00007ff80e781f18 libc.prx+0x41f18
  stack return address candidates:
6638/7444 Test #6658: guest_cpu_time_clocks .....................................................................................................   Passed    1.40 sec
          Start 6660: guest_freebsd_clocks
6639/7444 Test #6659: guest_usleep ..............................................................................................................   Passed    0.47 sec
          Start 6661: guest_kernel_convert_time
6640/7444 Test #6661: guest_kernel_convert_time .................................................................................................   Passed    0.35 sec
          Start 6662: guest_kernel_sys_time
6641/7444 Test #6662: guest_kernel_sys_time .....................................................................................................   Passed    0.77 sec
          Start 6663: guest_kernel_gettimeofday
6642/7444 Test #6660: guest_freebsd_clocks ......................................................................................................   Passed    1.45 sec
          Start 6664: guest_thread_cpu_clock
6643/7444 Test #6663: guest_kernel_gettimeofday .................................................................................................   Passed    0.17 sec
          Start 6665: guest_kernel_clock
6644/7444 Test #6602: guest_sandbox_certificate_race ............................................................................................   Passed   17.96 sec
          Start 6666: guest_socket_descriptor_flags
6645/7444 Test #6645: guest_pthread_final_release_race ..........................................................................................   Passed    6.83 sec
          Start 6667: guest_nanosleep
6646/7444 Test #6665: guest_kernel_clock ........................................................................................................   Passed    0.14 sec
          Start 6668: guest_nanosleep_timer_self_test
6647/7444 Test #6666: guest_socket_descriptor_flags ......................................................................................
```
