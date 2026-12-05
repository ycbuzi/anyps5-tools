# #29066 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47514225910
head af99386f6f merged into main 6a4552660b as 12f6138c29; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1424s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7711; run 2: 99% tests passed, 3 tests failed out of 7711
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6897/7711 Test #6916: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.60 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff68afc18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 576
    #0 0x00007ffa17352ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffa17352dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffa3bfb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa3bd6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa3bd6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff68afc38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa3e692550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff68afc176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff68afc1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff68afc13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff68afc1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffa3cdf4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffa3e6bedcb ntdll.dll+0x7edcb
  all threads:
  thread 3340 '': rip 0x00007ffa3e6e3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000140f558 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa3e64b77f ntdll.dll+0xb77f
      0x00007ffa3cdf4f80 KERNEL32.DLL+0x14f80
      0x00007ffa3e6bedcb ntdll.dll+0x7edcb
  thread 2940 '': rip 0x00007ffa3e6e3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000160f678 rbp 0x0000000000000000
--
   5/7711 Test #6916: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff68afc18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 130700
    #0 0x00007ffa175a2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffa175a2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffa3bfb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa3bd6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa3bd6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff68afc38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa3e692550 ntdll.dll+0x52550
6563/7711 Test #6581: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5740
    #0 0x00007ffa175a2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffa175a2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffa3bfb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa3bd6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa3bd6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff76bdd182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff76bddde7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffa3e65bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffa3e692500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff76bdd176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff76bdd2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff76bdd13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff76bdd1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffa3cdf4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffa3e6bedcb ntdll.dll+0x7edcb
  all threads:
  thread 7516 '': rip 0x00007ffa3e6e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018dfa48 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa3e64b77f ntdll.dll+0xb77f
      0x00007ffa3cdf4f80 KERNEL32.DLL+0x14f80
--
   3/7711 Test #6581: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 488 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 130916
   
```
