# #25949 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46901578171
head 3b05b3ebf2 merged into main fc294cbbb5 as 138b9ae0c1; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 618s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7498; run 2: 99% tests passed, 3 tests failed out of 7498
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6693/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.41 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 1000 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff63f8218e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6232
    #0 0x00007ff974171f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff974172125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9a512402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a590bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a590cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff63f8238d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9a7b52550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff63f82176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff63f821da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff63f8213ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff63f821080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9a5a34f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9a7b7edcb ntdll.dll+0x7edcb
  all threads:
  thread 8056 '': rip 0x00007ff9a7ba3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014dfae8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9a7b0b77f ntdll.dll+0xb77f
      0x00007ff9a5a34f80 KERNEL32.DLL+0x14f80
      0x00007ff9a7b7edcb ntdll.dll+0x7edcb
  thread 4416 '': rip 0x00007ff9a7ba3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016df878 rbp 0x0000000000000000
--
   5/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.89 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff63f8218e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 9024
    #0 0x00007ff981151f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff981152125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9a512402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a590bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a590cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff63f8238d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9a7b52550 ntdll.dll+0x52550
6362/7498 Test #6380: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 576
    #0 0x00007ff9817b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9817b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9a512402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a590bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a590cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff77fd4182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff77fd4de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff9a7b1bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff9a7b52500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff77fd4176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff77fd42258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff77fd413ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff77fd41080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff9a5a34f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff9a7b7edcb ntdll.dll+0x7edcb
  all threads:
  thread 7372 '': rip 0x00007ff9a7ba3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018ef5b8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9a7b0b77f ntdll.dll+0xb77f
      0x00007ff9a5a34f80 KERNEL32.DLL+0x14f80
--
   3/7498 Test #6380: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.17 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABR
```
