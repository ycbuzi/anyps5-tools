# #24528 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45274235794
head 81b4bc374f merged into main 5ae28f2373 as 5b84ee0db8; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2663s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6815; run 2: 99% tests passed, 3 tests failed out of 6815
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6060/6815 Test #6074: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.59 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 517 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6dc2418e0 arg=0000000000000000 self=000000000116c060
FATAL: abort() (SIGABRT) on thread 2612
    #0 0x00007ff836d11518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff836d11725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff85ae4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff85ab4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff85ab4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6dc2438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff85d5f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6dc24176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6dc241da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6dc2413ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6dc241080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff85bc04f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff85d61edcb ntdll.dll+0x7edcb
  all threads:
  thread 752 '': rip 0x00007ff85d643ec4 ntdll.dll+0xa3ec4 rsp 0x000000000151fa68 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff85d5ab77f ntdll.dll+0xb77f
      0x00007ff85bc04f80 KERNEL32.DLL+0x14f80
      0x00007ff85d61edcb ntdll.dll+0x7edcb
  thread 6272 '': rip 0x00007ff85d643ec4 ntdll.dll+0xa3ec4 rsp 0x000000000176fc18 rbp 0x0000000000000000
--
   5/6815 Test #6074: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.94 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6dc2418e0 arg=0000000000000000 self=0000000001579db0
FATAL: abort() (SIGABRT) on thread 69664
    #0 0x00007ff836d11518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff836d11725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff85ae4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff85ab4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff85ab4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6dc2438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff85d5f2550 ntdll.dll+0x52550
5744/6815 Test #5757: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5136
    #0 0x00007ff836d11518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff836d11725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff85ae4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff85ab4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff85ab4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff643e3180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff643e3eb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ff85d5bbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff85d5f2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff643e3176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff643e32e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff643e313ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff643e31080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff85bc04f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff85d61edcb ntdll.dll+0x7edcb
  all threads:
  thread 8172 '': rip 0x00007ff85d643ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010af588 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff85d5ab77f ntdll.dll+0xb77f
      0x00007ff85bc04f80 KERNEL32.DLL+0x14f80
--
   3/6815 Test #5757: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABR
```
