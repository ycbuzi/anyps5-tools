# #22667 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46771916053
head 2a7600de0a merged into main 7d3d015fee as 1832d056f9; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 730s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7508; run 2: 99% tests passed, 3 tests failed out of 7508
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6701/7508 Test #6722: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.48 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7390918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5916
    #0 0x00007ffe11941f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe11942125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffe2fd8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe2fa9bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe2fa9cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7390938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffe32372550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff73909176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff739091da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7390913ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff739091080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffe31114f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffe3239edcb ntdll.dll+0x7edcb
  all threads:
  thread 5980 '': rip 0x00007ffe323c3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000193faa8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffe3232b77f ntdll.dll+0xb77f
      0x00007ffe31114f80 KERNEL32.DLL+0x14f80
      0x00007ffe3239edcb ntdll.dll+0x7edcb
  thread 5892 '': rip 0x00007ffe323c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001b3f598 rbp 0x0000000000000000
--
   5/7508 Test #6722: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7390918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 80440
    #0 0x00007ffe11af1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe11af2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffe2fd8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe2fa9bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe2fa9cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7390938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffe32372550 ntdll.dll+0x52550
6372/7508 Test #6390: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5792
    #0 0x00007ffe16791f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe16792125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffe2fd8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe2fa9bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe2fa9cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff780fa182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff780fade7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffe3233bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffe32372500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff780fa176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff780fa2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff780fa13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff780fa1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffe31114f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffe3239edcb ntdll.dll+0x7edcb
  all threads:
  thread 980 '': rip 0x00007ffe323c3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010bf978 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffe3232b77f ntdll.dll+0xb77f
      0x00007ffe31114f80 KERNEL32.DLL+0x14f80
--
   3/7508 Test #6390: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 486 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABR
```
