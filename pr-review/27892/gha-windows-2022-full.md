# #27892 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46420181153
head bfa6b8e82d merged into main 809a271099 as c2c143af90; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 619s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7488; run 2: 99% tests passed, 3 tests failed out of 7488
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6681/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.97 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff75fb918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3780
    #0 0x00007ff89f8b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff89f8b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8c243402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8c1f8bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8c1f8cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff75fb938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8c4a32550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff75fb9176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff75fb91da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff75fb913ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff75fb91080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff8c39b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff8c4a5edcb ntdll.dll+0x7edcb
  all threads:
  thread 8128 '': rip 0x00007ff8c4a83ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000d2f708 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff8c49eb77f ntdll.dll+0xb77f
      0x00007ff8c39b4f80 KERNEL32.DLL+0x14f80
      0x00007ff8c4a5edcb ntdll.dll+0x7edcb
  thread 1400 '': rip 0x00007ff8c4a83ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000f2f468 rbp 0x0000000000000000
--
   5/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff75fb918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 121572
    #0 0x00007ff89db11f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff89db12125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8c243402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8c1f8bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8c1f8cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff75fb938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8c4a32550 ntdll.dll+0x52550
6352/7488 Test #6370: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 3912
    #0 0x00007ff89f8b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff89f8b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8c243402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8c1f8bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8c1f8cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7ac02182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7ac02de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff8c49fbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff8c4a32500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7ac02176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7ac022258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7ac0213ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7ac021080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff8c39b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff8c4a5edcb ntdll.dll+0x7edcb
  all threads:
  thread 7640 '': rip 0x00007ff8c4a83ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000fdf5b8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff8c49eb77f ntdll.dll+0xb77f
      0x00007ff8c39b4f80 KERNEL32.DLL+0x14f80
--
   3/7488 Test #6370: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
