# #24756 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47431875697
head 1ac7796a16 merged into main c1580d03da as 9dc43fffb4; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 896s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7657; run 2: 99% tests passed, 3 tests failed out of 7657
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6841/7657 Test #6862: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.56 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff62b0d18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7116
    #0 0x00007ff86dfe2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff86dfe2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff890d8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff890b0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff890b0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff62b0d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff893372550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff62b0d176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff62b0d1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff62b0d13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff62b0d1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff891f64f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff89339edcb ntdll.dll+0x7edcb
  all threads:
  thread 7988 '': rip 0x00007ff8933c3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014ef7e8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff89332b77f ntdll.dll+0xb77f
      0x00007ff891f64f80 KERNEL32.DLL+0x14f80
      0x00007ff89339edcb ntdll.dll+0x7edcb
  thread 8108 '': rip 0x00007ff8933c3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016ef988 rbp 0x0000000000000000
--
   5/7657 Test #6862: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.89 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff62b0d18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 125112
    #0 0x00007ff86fa82ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff86fa82dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff890d8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff890b0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff890b0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff62b0d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff893372550 ntdll.dll+0x52550
6509/7657 Test #6527: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.13 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 6092
    #0 0x00007ff86dfe2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff86dfe2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff890d8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff890b0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff890b0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff60814182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff60814de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff89333bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff893372500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff60814176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff608142258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6081413ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff608141080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff891f64f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff89339edcb ntdll.dll+0x7edcb
  all threads:
  thread 7696 '': rip 0x00007ff8933c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a5f938 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff89332b77f ntdll.dll+0xb77f
      0x00007ff891f64f80 KERNEL32.DLL+0x14f80
--
   3/7657 Test #6527: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
