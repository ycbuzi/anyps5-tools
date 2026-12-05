# #28744 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47538805701
head 2a896f98a9 merged into main b178c52329 as 18eeaf2896; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 3538s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7705; run 2: 99% tests passed, 3 tests failed out of 7705
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6890/7705 Test #6910: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.40 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 473 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff6d6ac18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7884
    #0 0x00007ff96ee52be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ff96ee52e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ff993e0402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff993b2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff993b2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d6ac38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff996532550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6d6ac176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6d6ac1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6d6ac13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6d6ac1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff994f94f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff99655edcb ntdll.dll+0x7edcb
  all threads:
  thread 1304 '': rip 0x00007ff996583ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014df678 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9964eb77f ntdll.dll+0xb77f
      0x00007ff994f94f80 KERNEL32.DLL+0x14f80
      0x00007ff99655edcb ntdll.dll+0x7edcb
  thread 7976 '': rip 0x00007ff996583ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016dfb08 rbp 0x0000000000000000
--
   5/7705 Test #6910: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.88 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff6d6ac18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 123236
    #0 0x00007ff96fc02be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ff96fc02e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ff993e0402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff993b2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff993b2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d6ac38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff996532550 ntdll.dll+0x52550
6557/7705 Test #6575: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7256
    #0 0x00007ff96ee52be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ff96ee52e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ff993e0402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff993b2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff993b2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff66139182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff66139de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff9964fbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff996532500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff66139176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff661392258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6613913ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff661391080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff994f94f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff99655edcb ntdll.dll+0x7edcb
  all threads:
  thread 5952 '': rip 0x00007ff996583ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c9f888 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9964eb77f ntdll.dll+0xb77f
      0x00007ff994f94f80 KERNEL32.DLL+0x14f80
--
   3/7705 Test #6575: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 506 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
