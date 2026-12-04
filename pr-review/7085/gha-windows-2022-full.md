# #7085 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47389518847
head 6e70d4e7eb merged into main 82a605ad2c as 60f0325e1e; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1569s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7638; run 2: 99% tests passed, 3 tests failed out of 7638
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6826/7638 Test #6846: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.51 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6c66218e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 768
    #0 0x00007ffce5712ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce5712dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0b8f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0bd3bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0bd3cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c66238d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd0e272550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6c662176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6c6621da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6c66213ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6c6621080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffd0dda4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffd0e29edcb ntdll.dll+0x7edcb
  all threads:
  thread 2416 '': rip 0x00007ffd0e2c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000eff4a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd0e22b77f ntdll.dll+0xb77f
      0x00007ffd0dda4f80 KERNEL32.DLL+0x14f80
      0x00007ffd0e29edcb ntdll.dll+0x7edcb
  thread 5840 '': rip 0x00007ffd0e2c3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010ff488 rbp 0x0000000000000000
--
   5/7638 Test #6846: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6c66218e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 124752
    #0 0x00007ffce5712ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce5712dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0b8f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0bd3bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0bd3cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c66238d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd0e272550 ntdll.dll+0x52550
6494/7638 Test #6512: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5064
    #0 0x00007ffce5712ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce5712dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0b8f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0bd3bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0bd3cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff71986182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff71986de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffd0e23bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffd0e272500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff71986176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff719862258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7198613ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff719861080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffd0dda4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffd0e29edcb ntdll.dll+0x7edcb
  all threads:
  thread 6048 '': rip 0x00007ffd0e2c3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014df608 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd0e22b77f ntdll.dll+0xb77f
      0x00007ffd0dda4f80 KERNEL32.DLL+0x14f80
--
   3/7638 Test #6512: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
