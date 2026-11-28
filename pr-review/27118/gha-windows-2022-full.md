# #27118 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45549817725
head 2076d89eef merged into main a39b73ebe0 as 576d69aec4; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1463s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6972; run 2: 99% tests passed, 4 tests failed out of 6972
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_json_string_text
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
6204/6972 Test #6218: guest_cpu_time_clocks .....................................................................................................   Passed    1.52 sec
          Start 6221: guest_kernel_convert_time
6205/6972 Test #6221: guest_kernel_convert_time .................................................................................................   Passed    0.15 sec
          Start 6222: guest_kernel_sys_time
6206/6972 Test #6220: guest_freebsd_clocks ......................................................................................................   Passed    0.87 sec
          Start 6223: guest_kernel_gettimeofday
6207/6972 Test #6222: guest_kernel_sys_time .....................................................................................................   Passed    0.14 sec
          Start 6224: guest_thread_cpu_clock
6208/6972 Test #6217: guest_getitimer ...........................................................................................................   Passed    1.89 sec
          Start 6225: guest_kernel_clock
6209/6972 Test #6223: guest_kernel_gettimeofday .................................................................................................   Passed    0.82 sec
          Start 6226: guest_socket_descriptor_flags
6210/6972 Test #6225: guest_kernel_clock ........................................................................................................   Passed    0.74 sec
          Start 6227: guest_nanosleep
6211/6972 Test #6226: guest_socket_descriptor_flags .............................................................................................   Passed    0.34 sec
          Start 6228: guest_nanosleep_timer_self_test
6212/6972 Test #6227: guest_nanosleep ...........................................................................................................   Passed    0.84 sec
          Start 6229: guest_sleep_wake
6213/6972 Test #6224: guest_thread_cpu_clock ....................................................................................................   Passed    3.00 sec
          Start 6230: guest_sleep_wake_coarse
6214/6972 Test #6229: guest_sleep_wake ..........................................................................................................   Passed    1.52 sec
          Start 6231: guest_clock_pause
6215/6972 Test #6230: guest_sleep_wake_coarse ...................................................................................................   Passed    0.48 sec
          Start 6232: guest_clock_pause_scaled
6216/6972 Test #6231: guest_clock_pause .........................................................................................................   Passed    0.39 sec
          Start 6233: guest_nanosleep_long_request
--
 392/6972 Test #6218: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.95 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 504 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7896418e0 arg=0000000000000000 self=0000000001369450
FATAL: abort() (SIGABRT) on thread 16252
    #0 0x00007ffd45ea1c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffd45ea1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffd7834402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd7804bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd7804cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7896438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd7a9d2550 ntdll.dll+0x52550
4604/6972 Test #4616: guest_json_string_text ....................................................................................................Exit code 0xc0000409***Exception:   0.24 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[libc] unhandled exception 'St13runtime_error' thrown from 00007ffd5368fcee
terminate called after throwing an instance of 'std::runtime_error'
  what():  FindText not implemented
FATAL: abort() (SIGABRT) on thread 5420
    #0 0x00007ffd53511c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffd53511ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffd7834402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd7804bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffd7a99a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ffd5368fcee libc.prx+0x1bfcee
    [rsp+0xb8] 0x00007ffd7804cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ffd5368fcee libc.prx+0x1bfcee
    [rsp+0xe8] 0x00007ffd535f12f2 libc.prx+0x1212f2
    [rsp+0x138] 0x00007ffd535f12b0 libc.prx+0x1212b0
    [rsp+0x148] 0x00007ffd535ead9c libc.prx+0x11ad9c
    [rsp+0x150] 0x00007ffd5368fcee libc.prx+0x1bfcee
    [rsp+0x168] 0x00007ffd5368fcee libc.prx+0x1bfcee
    [rsp+0x178] 0x00007ffd535fbd03 libc.prx+0x12bd03
    [rsp+0x190] 0x00007ffd5368fcee libc.prx+0x1bfcee
    [rsp+0x278] 0x00007ffd535fd12e libc.prx+0x12d12e
    [rsp+0x2a8] 0x00007ffd5368fcee libc.prx+0x1bfcee
    [rsp+0x2c8] 0x00007ffd563d182d libSceJson2.prx+0x182d
--
   2/6972 Test #4616: guest_json_string_text ....................................................................................................Exit code 0xc0000409***Exception
```
