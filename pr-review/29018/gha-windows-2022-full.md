# #29018 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47459064110
head ee97a506df merged into main 7eb6507907 as 9962d29fbd; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 4046s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7666; run 2: 99% tests passed, 3 tests failed out of 7666
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6850/7666 Test #6871: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.62 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6c40018e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1504
    #0 0x00007ffce4452ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce4452dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0a72402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0adbbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0adbcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c40038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd0d0d2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6c400176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6c4001da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6c40013ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6c4001080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffd0bde4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffd0d0fedcb ntdll.dll+0x7edcb
  all threads:
  thread 6696 '': rip 0x00007ffd0d123ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000fefb98 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd0d08b77f ntdll.dll+0xb77f
      0x00007ffd0bde4f80 KERNEL32.DLL+0x14f80
      0x00007ffd0d0fedcb ntdll.dll+0x7edcb
  thread 7960 '': rip 0x00007ffd0d123ec4 ntdll.dll+0xa3ec4 rsp 0x00000000011efbd8 rbp 0x0000000000000000
--
   5/7666 Test #6871: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6c40018e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 127484
    #0 0x00007ffce6792ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce6792dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0a72402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0adbbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0adbcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c40038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd0d0d2550 ntdll.dll+0x52550
6518/7666 Test #6536: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7384
    #0 0x00007ffce4452ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce4452dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0a72402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0adbbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0adbcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff681bf182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff681bfde7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffd0d09bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffd0d0d2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff681bf176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff681bf2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff681bf13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff681bf1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffd0bde4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffd0d0fedcb ntdll.dll+0x7edcb
  all threads:
  thread 704 '': rip 0x00007ffd0d123ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018dfaa8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd0d08b77f ntdll.dll+0xb77f
      0x00007ffd0bde4f80 KERNEL32.DLL+0x14f80
--
   3/7666 Test #6536: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
