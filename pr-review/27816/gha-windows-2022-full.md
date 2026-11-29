# #27816 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46271466463
head dc2d3bbfca merged into main 6b222c7ccd as 32dc42038b; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 2727s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7461; run 2: 99% tests passed, 3 tests failed out of 7461
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6654/7461 Test #6675: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff63d2a18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7320
    #0 0x00007ffc4a5e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc4a5e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc6b6c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc6bbcbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc6bbccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff63d2a38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc6deb2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff63d2a176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff63d2a1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff63d2a13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff63d2a1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc6c4d4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc6dededcb ntdll.dll+0x7edcb
  all threads:
  thread 580 '': rip 0x00007ffc6df03ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e7f548 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc6de6b77f ntdll.dll+0xb77f
      0x00007ffc6c4d4f80 KERNEL32.DLL+0x14f80
      0x00007ffc6dededcb ntdll.dll+0x7edcb
  thread 4872 '': rip 0x00007ffc6df03ec4 ntdll.dll+0xa3ec4 rsp 0x000000000107fa38 rbp 0x0000000000000000
--
   5/7461 Test #6675: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.95 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff63d2a18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 134752
    #0 0x00007ffc4af81f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc4af82125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc6b6c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc6bbcbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc6bbccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff63d2a38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc6deb2550 ntdll.dll+0x52550
6326/7461 Test #6344: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 3984
    #0 0x00007ffc4a5e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc4a5e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc6b6c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc6bbcbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc6bbccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6f2ee182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff6f2eede7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffc6de7bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffc6deb2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff6f2ee176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff6f2ee2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6f2ee13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff6f2ee1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffc6c4d4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffc6dededcb ntdll.dll+0x7edcb
  all threads:
  thread 5356 '': rip 0x00007ffc6df03ec4 ntdll.dll+0xa3ec4 rsp 0x000000000135fbe8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc6de6b77f ntdll.dll+0xb77f
      0x00007ffc6c4d4f80 KERNEL32.DLL+0x14f80
--
   4/7461 Test #6344: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.31 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 134976
   
```
