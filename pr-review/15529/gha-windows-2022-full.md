# #15529 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47304333539
head 244fb62f95 merged into main fa20db33be as f5e5135627; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1682s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7624; run 2: 99% tests passed, 3 tests failed out of 7624
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6812/7624 Test #6833: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.55 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 491 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7e56818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2256
    #0 0x00007ffb24632ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb24632dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffb47f4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb4862bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb4862cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7e56838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb4a8b2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7e568176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7e5681da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7e56813ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7e5681080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb4a084f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb4a8dedcb ntdll.dll+0x7edcb
  all threads:
  thread 7360 '': rip 0x00007ffb4a903ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000edf748 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb4a86b77f ntdll.dll+0xb77f
      0x00007ffb4a084f80 KERNEL32.DLL+0x14f80
      0x00007ffb4a8dedcb ntdll.dll+0x7edcb
  thread 668 '': rip 0x00007ffb4a903ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010df9b8 rbp 0x0000000000000000
--
   5/7624 Test #6833: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.96 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 504 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7e56818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 4584
    #0 0x00007ffb24632ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb24632dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffb47f4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb4862bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb4862cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7e56838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb4a8b2550 ntdll.dll+0x52550
6481/7624 Test #6499: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 436
    #0 0x00007ffb23112ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb23112dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffb47f4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb4862bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb4862cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c97a182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff6c97ade7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffb4a87bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffb4a8b2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff6c97a176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff6c97a2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6c97a13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff6c97a1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffb4a084f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffb4a8dedcb ntdll.dll+0x7edcb
  all threads:
  thread 5952 '': rip 0x00007ffb4a903ec4 ntdll.dll+0xa3ec4 rsp 0x000000000175fb68 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb4a86b77f ntdll.dll+0xb77f
      0x00007ffb4a084f80 KERNEL32.DLL+0x14f80
--
   3/7624 Test #6499: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.27 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 4384
    #0 0
```
