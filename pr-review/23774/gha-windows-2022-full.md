# #23774 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47044198129
head 85bad3a7eb merged into main cde48b5800 as 35af5ce332; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 3172s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7517; run 2: 99% tests passed, 3 tests failed out of 7517
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6710/7517 Test #6731: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.50 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6587618e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3068
    #0 0x00007fffef582398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007fffef5825a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff80ec3402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80e9fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80e9fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6587638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8110b2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff65876176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff658761da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6587613ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff658761080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff8104b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff8110dedcb ntdll.dll+0x7edcb
  all threads:
  thread 5852 '': rip 0x00007ff811103ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a9f5c8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff81106b77f ntdll.dll+0xb77f
      0x00007ff8104b4f80 KERNEL32.DLL+0x14f80
      0x00007ff8110dedcb ntdll.dll+0x7edcb
  thread 2876 '': rip 0x00007ff811103ec4 ntdll.dll+0xa3ec4 rsp 0x00000000025af4f8 rbp 0x0000000000000000
--
   5/7517 Test #6731: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6587618e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122432
    #0 0x00007fffef582398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007fffef5825a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff80ec3402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80e9fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80e9fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6587638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8110b2550 ntdll.dll+0x52550
6381/7517 Test #6399: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7912
    #0 0x00007fffef582398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007fffef5825a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff80ec3402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80e9fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80e9fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff72c76182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff72c76de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff81107bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff8110b2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff72c76176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff72c762258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff72c7613ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff72c761080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff8104b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff8110dedcb ntdll.dll+0x7edcb
  all threads:
  thread 7080 '': rip 0x00007ff811103ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000aaf9a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff81106b77f ntdll.dll+0xb77f
      0x00007ff8104b4f80 KERNEL32.DLL+0x14f80
--
   3/7517 Test #6399: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
