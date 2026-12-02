# #27893 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46949729777
head 6c03da53fb merged into main 5cf487d168 as 96a8e28c1f; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 645s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7498; run 2: 99% tests passed, 3 tests failed out of 7498
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6691/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.50 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7e2e818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 8092
    #0 0x00007ffa92c71f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffa92c72125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffab724402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffab6e4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffab6e4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7e2e838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffab98f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7e2e8176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7e2e81da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7e2e813ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7e2e81080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffab8eb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffab991edcb ntdll.dll+0x7edcb
  all threads:
  thread 7200 '': rip 0x00007ffab9943ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000eef648 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffab98ab77f ntdll.dll+0xb77f
      0x00007ffab8eb4f80 KERNEL32.DLL+0x14f80
      0x00007ffab991edcb ntdll.dll+0x7edcb
  thread 1312 '': rip 0x00007ffab9943ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010ef8a8 rbp 0x0000000000000000
--
   5/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7e2e818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 123068
    #0 0x00007ffa931e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffa931e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffab724402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffab6e4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffab6e4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7e2e838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffab98f2550 ntdll.dll+0x52550
6362/7498 Test #6380: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 6152
    #0 0x00007ffa92c61f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffa92c62125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffab724402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffab6e4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffab6e4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff70cf6182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff70cf6de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffab98bbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffab98f2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff70cf6176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff70cf62258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff70cf613ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff70cf61080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffab8eb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffab991edcb ntdll.dll+0x7edcb
  all threads:
  thread 8128 '': rip 0x00007ffab9943ec4 ntdll.dll+0xa3ec4 rsp 0x000000000104f7a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffab98ab77f ntdll.dll+0xb77f
      0x00007ffab8eb4f80 KERNEL32.DLL+0x14f80
--
   3/7498 Test #6380: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
