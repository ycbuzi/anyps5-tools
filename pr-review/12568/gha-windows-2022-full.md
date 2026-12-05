# #12568 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47459064110
head 2a8bf9ee17 merged into main 7eb6507907 as f5f4140811; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 3819s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7699; run 2: 99% tests passed, 3 tests failed out of 7699
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6885/7699 Test #6904: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.52 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 538 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff794ce18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7084
    #0 0x00007fff8db12ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fff8db12dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fffabe2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffac24bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffac24cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff794ce38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fffae552550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff794ce176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff794ce1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff794ce13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff794ce1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fffad814f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fffae57edcb ntdll.dll+0x7edcb
  all threads:
  thread 7432 '': rip 0x00007fffae5a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000145f858 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffae50b77f ntdll.dll+0xb77f
      0x00007fffad814f80 KERNEL32.DLL+0x14f80
      0x00007fffae57edcb ntdll.dll+0x7edcb
  thread 3108 '': rip 0x00007fffae5a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000165f638 rbp 0x0000000000000000
--
   5/7699 Test #6904: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff794ce18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 127668
    #0 0x00007fff8e652ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fff8e652dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fffabe2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffac24bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffac24cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff794ce38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fffae552550 ntdll.dll+0x52550
6551/7699 Test #6569: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 556
    #0 0x00007fff8db12ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fff8db12dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fffabe2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffac24bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffac24cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7ff87182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7ff87de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007fffae51bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007fffae552500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7ff87176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7ff872258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7ff8713ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7ff871080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007fffad814f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007fffae57edcb ntdll.dll+0x7edcb
  all threads:
  thread 1892 '': rip 0x00007fffae5a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000eff658 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffae50b77f ntdll.dll+0xb77f
      0x00007fffad814f80 KERNEL32.DLL+0x14f80
--
   3/7699 Test #6569: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.30 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not
```
