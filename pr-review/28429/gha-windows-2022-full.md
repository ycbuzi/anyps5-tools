# #28429 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47044198129
head 9f327d4217 merged into main cde48b5800 as 0e73e130b5; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 2917s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7518; run 2: 99% tests passed, 3 tests failed out of 7518
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6712/7518 Test #6732: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.41 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6dc8b18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1180
    #0 0x00007ffbe3372398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffbe33725a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffc09a7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc094fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc094fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6dc8b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc0bef2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6dc8b176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6dc8b1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6dc8b13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6dc8b1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc0a9d4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc0bf1edcb ntdll.dll+0x7edcb
  all threads:
  thread 5676 '': rip 0x00007ffc0bf43ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000fff728 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc0beab77f ntdll.dll+0xb77f
      0x00007ffc0a9d4f80 KERNEL32.DLL+0x14f80
      0x00007ffc0bf1edcb ntdll.dll+0x7edcb
  thread 2440 '': rip 0x00007ffc0bf43ec4 ntdll.dll+0xa3ec4 rsp 0x00000000011ff558 rbp 0x0000000000000000
--
   5/7518 Test #6732: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6dc8b18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 117048
    #0 0x00007ffbe7b92398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffbe7b925a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffc09a7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc094fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc094fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6dc8b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc0bef2550 ntdll.dll+0x52550
6382/7518 Test #6400: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 2076
    #0 0x00007ffbe49b2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffbe49b25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffc09a7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc094fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc094fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7de93182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7de93de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffc0bebbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffc0bef2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7de93176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7de932258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7de9313ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7de931080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffc0a9d4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffc0bf1edcb ntdll.dll+0x7edcb
  all threads:
  thread 2588 '': rip 0x00007ffc0bf43ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014cf598 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc0beab77f ntdll.dll+0xb77f
      0x00007ffc0a9d4f80 KERNEL32.DLL+0x14f80
--
   3/7518 Test #6400: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could no
```
