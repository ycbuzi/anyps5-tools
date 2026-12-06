# #28928 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47569300182
head 5536c4df0a merged into main e024c32460 as f698681d61; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1813s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7920; run 2: 99% tests passed, 3 tests failed out of 7920
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
7104/7920 Test #7125: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.31 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1142 RunThread] RunThread entry=0x7ff7810b18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5724
    #0 0x00007fff31e92be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007fff31e92e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007fff5820402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff580ebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff580ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7810b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff5a732550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7810b176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7810b1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7810b13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7810b1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff59894f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff5a75edcb ntdll.dll+0x7edcb
  all threads:
  thread 3092 '': rip 0x00007fff5a783ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e0fa38 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff5a6eb77f ntdll.dll+0xb77f
      0x00007fff59894f80 KERNEL32.DLL+0x14f80
      0x00007fff5a75edcb ntdll.dll+0x7edcb
  thread 5628 '': rip 0x00007fff5a783ec4 ntdll.dll+0xa3ec4 rsp 0x000000000100fc18 rbp 0x0000000000000000
--
   5/7920 Test #7125: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.86 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1142 RunThread] RunThread entry=0x7ff7810b18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 124704
    #0 0x00007fff34322be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007fff34322e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007fff5820402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff580ebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff580ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7810b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff5a732550 ntdll.dll+0x52550
6771/7920 Test #6790: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 6180
    #0 0x00007fff34322be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007fff34322e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007fff5820402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff580ebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff580ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7df85182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7df85de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007fff5a6fbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007fff5a732500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7df85176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7df852258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7df8513ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7df851080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007fff59894f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007fff5a75edcb ntdll.dll+0x7edcb
  all threads:
  thread 5632 '': rip 0x00007fff5a783ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e2fa28 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff5a6eb77f ntdll.dll+0xb77f
      0x00007fff59894f80 KERNEL32.DLL+0x14f80
--
   3/7920 Test #6790: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.32 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
