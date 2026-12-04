# #28453 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47226226806
head 78a862c399 merged into main 5ff6ec4365 as edbb020744; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1177s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7572; run 2: 99% tests passed, 3 tests failed out of 7572
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6765/7572 Test #6785: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 504 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7e18a18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2336
    #0 0x00007ffae9b92398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffae9b925a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffb0df6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb0e38bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb0e38cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7e18a38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb10752550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7e18a176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7e18a1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7e18a13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7e18a1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb0f274f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb1077edcb ntdll.dll+0x7edcb
  all threads:
  thread 3704 '': rip 0x00007ffb107a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000147f4d8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb1070b77f ntdll.dll+0xb77f
      0x00007ffb0f274f80 KERNEL32.DLL+0x14f80
      0x00007ffb1077edcb ntdll.dll+0x7edcb
  thread 7996 '': rip 0x00007ffb107a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000167f8d8 rbp 0x0000000000000000
--
   5/7572 Test #6785: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7e18a18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 124036
    #0 0x00007ffaec622398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffaec6225a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffb0df6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb0e38bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb0e38cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7e18a38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb10752550 ntdll.dll+0x52550
6434/7572 Test #6452: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 8120
    #0 0x00007ffae9b92398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffae9b925a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffb0df6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb0e38bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb0e38cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff773c8182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff773c8de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffb1071bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffb10752500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff773c8176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff773c82258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff773c813ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff773c81080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffb0f274f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffb1077edcb ntdll.dll+0x7edcb
  all threads:
  thread 4380 '': rip 0x00007ffb107a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000191f6e8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb1070b77f ntdll.dll+0xb77f
      0x00007ffb0f274f80 KERNEL32.DLL+0x14f80
--
   3/7572 Test #6452: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 489 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
