# #20248 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46994492847
head 0f082a0b98 merged into main b396d834cb as 96f8e825c3; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1581s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7499; run 2: 99% tests passed, 3 tests failed out of 7499
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6693/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.37 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 507 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff723ce18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6372
    #0 0x00007ffcbb071f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffcbb072125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffcdc0b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcdbf4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcdbf4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff723ce38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcde652550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff723ce176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff723ce1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff723ce13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff723ce1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffcdc764f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffcde67edcb ntdll.dll+0x7edcb
  all threads:
  thread 6576 '': rip 0x00007ffcde6a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000184f6a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcde60b77f ntdll.dll+0xb77f
      0x00007ffcdc764f80 KERNEL32.DLL+0x14f80
      0x00007ffcde67edcb ntdll.dll+0x7edcb
  thread 532 '': rip 0x00007ffcde6a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001a4f568 rbp 0x0000000000000000
--
   5/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff723ce18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 124800
    #0 0x00007ffcbb0f1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffcbb0f2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffcdc0b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcdbf4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcdbf4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff723ce38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcde652550 ntdll.dll+0x52550
6363/7499 Test #6381: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5432
    #0 0x00007ffcbb031f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffcbb032125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffcdc0b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcdbf4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcdbf4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7ee87182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7ee87de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffcde61bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffcde652500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7ee87176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7ee872258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7ee8713ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7ee871080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffcdc764f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffcde67edcb ntdll.dll+0x7edcb
  all threads:
  thread 3792 '': rip 0x00007ffcde6a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000189f668 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcde60b77f ntdll.dll+0xb77f
      0x00007ffcdc764f80 KERNEL32.DLL+0x14f80
--
   3/7499 Test #6381: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
