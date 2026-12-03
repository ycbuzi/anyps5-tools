# #24445 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47044198129
head e9e2649b20 merged into main cde48b5800 as fb2affafc3; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 3190s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7517; run 2: 99% tests passed, 3 tests failed out of 7517
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6711/7517 Test #6731: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.42 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7445e18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5048
    #0 0x00007ff88b9d2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ff88b9d25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff8ae8f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8ae62bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8ae62cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7445e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8b0f72550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7445e176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7445e1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7445e13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7445e1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff8afa94f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff8b0f9edcb ntdll.dll+0x7edcb
  all threads:
  thread 6780 '': rip 0x00007ff8b0fc3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000170f6a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff8b0f2b77f ntdll.dll+0xb77f
      0x00007ff8afa94f80 KERNEL32.DLL+0x14f80
      0x00007ff8b0f9edcb ntdll.dll+0x7edcb
  thread 2224 '': rip 0x00007ff8b0fc3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000190f458 rbp 0x0000000000000000
--
   5/7517 Test #6731: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7445e18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122852
    #0 0x00007ff88bfa2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ff88bfa25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff8ae8f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8ae62bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8ae62cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7445e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8b0f72550 ntdll.dll+0x52550
6381/7517 Test #6399: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 4740
    #0 0x00007ff88b9d2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ff88b9d25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff8ae8f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8ae62bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8ae62cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff63759182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff63759de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff8b0f3bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff8b0f72500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff63759176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff637592258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6375913ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff637591080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff8afa94f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff8b0f9edcb ntdll.dll+0x7edcb
  all threads:
  thread 3240 '': rip 0x00007ff8b0fc3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014ff728 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff8b0f2b77f ntdll.dll+0xb77f
      0x00007ff8afa94f80 KERNEL32.DLL+0x14f80
--
   3/7517 Test #6399: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 491 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
