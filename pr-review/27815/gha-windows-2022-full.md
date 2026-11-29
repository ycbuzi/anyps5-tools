# #27815 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46254108751
head 33946b4667 merged into main 55106ef002 as 25f0e606dd; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 3205s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7445; run 2: 99% tests passed, 3 tests failed out of 7445
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window windows_write_watch
new failures: guest_cpu_time_clocks

## failure output
```
6638/7445 Test #6659: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff686a318e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1360
    #0 0x00007ff9f69a1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9f69a2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa1abb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa1affbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa1affcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff686a338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa1d212550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff686a3176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff686a31da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff686a313ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff686a31080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffa1c624f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffa1d23edcb ntdll.dll+0x7edcb
  all threads:
  thread 3920 '': rip 0x00007ffa1d263ec4 ntdll.dll+0xa3ec4 rsp 0x00000000013cf968 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa1d1cb77f ntdll.dll+0xb77f
      0x00007ffa1c624f80 KERNEL32.DLL+0x14f80
      0x00007ffa1d23edcb ntdll.dll+0x7edcb
  thread 7088 '': rip 0x00007ffa1d263ec4 ntdll.dll+0xa3ec4 rsp 0x00000000015cf868 rbp 0x0000000000000000
--
   6/7445 Test #6659: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff686a318e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122636
    #0 0x00007ff9f6751f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9f6752125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa1abb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa1affbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa1affcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff686a338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa1d212550 ntdll.dll+0x52550
6310/7445 Test #6328: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 2892
    #0 0x00007ff9f49e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9f49e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa1abb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa1affbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa1affcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff74e78182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff74e78de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffa1d1dbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffa1d212500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff74e78176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff74e782258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff74e7813ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff74e781080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffa1c624f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffa1d23edcb ntdll.dll+0x7edcb
  all threads:
  thread 1920 '': rip 0x00007ffa1d263ec4 ntdll.dll+0xa3ec4 rsp 0x000000000127f9c8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa1d1cb77f ntdll.dll+0xb77f
      0x00007ffa1c624f80 KERNEL32.DLL+0x14f80
--
   3/7445 Test #6328: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
