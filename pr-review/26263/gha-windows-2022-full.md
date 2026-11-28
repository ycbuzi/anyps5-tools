# #26263 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45210292313
head 597d907f07 merged into main be3ef30cb4 as 6be7744b55; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 996s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6803; run 2: 99% tests passed, 3 tests failed out of 6803
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6050/6803 Test #6062: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.39 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7d32618e0 arg=0000000000000000 self=0000000000f0c060
FATAL: abort() (SIGABRT) on thread 2312
    #0 0x00007ff985f91518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff985f91725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff9a9b5402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a9fbbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a9fbcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7d32638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9ac372550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7d326176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7d3261da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7d32613ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7d3261080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9aa804f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9ac39edcb ntdll.dll+0x7edcb
  all threads:
  thread 5552 '': rip 0x00007ff9ac3c3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000121f548 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9ac32b77f ntdll.dll+0xb77f
      0x00007ff9aa804f80 KERNEL32.DLL+0x14f80
      0x00007ff9ac39edcb ntdll.dll+0x7edcb
  thread 5412 '': rip 0x00007ff9ac3c3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000141fb38 rbp 0x0000000000000000
--
   5/6803 Test #6062: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7d32618e0 arg=0000000000000000 self=000000000093f670
FATAL: abort() (SIGABRT) on thread 65656
    #0 0x00007ff985f91518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff985f91725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff9a9b5402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a9fbbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a9fbcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7d32638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9ac372550 ntdll.dll+0x52550
5732/6803 Test #5745: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 1524
    #0 0x00007ff985f91518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff985f91725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff9a9b5402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a9fbbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a9fbcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff67103180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff67103eb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ff9ac33bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff9ac372500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff67103176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff671032e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff6710313ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff671031080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff9aa804f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff9ac39edcb ntdll.dll+0x7edcb
  all threads:
  thread 5948 '': rip 0x00007ff9ac3c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c5fa18 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9ac32b77f ntdll.dll+0xb77f
      0x00007ff9aa804f80 KERNEL32.DLL+0x14f80
--
   3/6803 Test #5745: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
