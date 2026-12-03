# #27384 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47083020700
head 1e41d3cfad merged into main 6bca7f558a as 729d5b3f62; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1481s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7523; run 2: 99% tests passed, 3 tests failed out of 7523
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6715/7523 Test #6736: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff70af718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3128
    #0 0x00007ffb66bd2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffb66bd25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffb8aeb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb8b39bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb8b39cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff70af738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb8d832550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff70af7176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff70af71da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff70af713ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff70af71080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb8cca4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb8d85edcb ntdll.dll+0x7edcb
  all threads:
  thread 3784 '': rip 0x00007ffb8d883ec4 ntdll.dll+0xa3ec4 rsp 0x00000000011ef7a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb8d7eb77f ntdll.dll+0xb77f
      0x00007ffb8cca4f80 KERNEL32.DLL+0x14f80
      0x00007ffb8d85edcb ntdll.dll+0x7edcb
  thread 2884 '': rip 0x00007ffb8d883ec4 ntdll.dll+0xa3ec4 rsp 0x00000000013ef828 rbp 0x0000000000000000
--
   5/7523 Test #6736: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff70af718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 121888
    #0 0x00007ffb67002398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffb670025a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffb8aeb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb8b39bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb8b39cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff70af738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb8d832550 ntdll.dll+0x52550
6386/7523 Test #6404: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 708
    #0 0x00007ffb66bd2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffb66bd25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffb8aeb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb8b39bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb8b39cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff769fa182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff769fade7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffb8d7fbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffb8d832500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff769fa176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff769fa2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff769fa13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff769fa1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffb8cca4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffb8d85edcb ntdll.dll+0x7edcb
  all threads:
  thread 6068 '': rip 0x00007ffb8d883ec4 ntdll.dll+0xa3ec4 rsp 0x000000000179fb98 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb8d7eb77f ntdll.dll+0xb77f
      0x00007ffb8cca4f80 KERNEL32.DLL+0x14f80
--
   3/7523 Test #6404: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
