# #29022 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47459064110
head c6ae34882e merged into main 7eb6507907 as e8dd2f7c06; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 4062s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7667; run 2: 99% tests passed, 3 tests failed out of 7667
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6852/7667 Test #6872: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.37 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6631318e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1988
    #0 0x00007fffd3762ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffd3762dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff805ee402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80628bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80628cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6631338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff808472550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff66313176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff663131da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6631313ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff663131080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff8072e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff80849edcb ntdll.dll+0x7edcb
  all threads:
  thread 4524 '': rip 0x00007ff8084c3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000149f698 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff80842b77f ntdll.dll+0xb77f
      0x00007ff8072e4f80 KERNEL32.DLL+0x14f80
      0x00007ff80849edcb ntdll.dll+0x7edcb
  thread 4320 '': rip 0x00007ff8084c3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000169f448 rbp 0x0000000000000000
--
   5/7667 Test #6872: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6631318e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 125100
    #0 0x00007fffdfa92ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffdfa92dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff805ee402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80628bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80628cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6631338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff808472550 ntdll.dll+0x52550
6519/7667 Test #6537: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 4556
    #0 0x00007fffe0922ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffe0922dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff805ee402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80628bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80628cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff661e4182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff661e4de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff80843bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff808472500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff661e4176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff661e42258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff661e413ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff661e41080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff8072e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff80849edcb ntdll.dll+0x7edcb
  all threads:
  thread 7776 '': rip 0x00007ff8084c3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000170f678 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff80842b77f ntdll.dll+0xb77f
      0x00007ff8072e4f80 KERNEL32.DLL+0x14f80
--
   3/7667 Test #6537: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 510 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
