# #26145 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45336464851
head 5ab3b98025 merged into main 61ab0babb5 as e4f7e404b4; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1163s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6841; run 2: 99% tests passed, 3 tests failed out of 6841
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6084/6841 Test #6098: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.40 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff72aa418e0 arg=0000000000000000 self=00000000013a1650
FATAL: abort() (SIGABRT) on thread 3012
    #0 0x00007fff3c0c1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007fff3c0c1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007fff5e5e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5e4fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5e4fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff72aa438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff60d92550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff72aa4176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff72aa41da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff72aa413ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff72aa41080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff5fe94f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff60dbedcb ntdll.dll+0x7edcb
  all threads:
  thread 4968 '': rip 0x00007fff60de3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000167f978 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff60d4b77f ntdll.dll+0xb77f
      0x00007fff5fe94f80 KERNEL32.DLL+0x14f80
      0x00007fff60dbedcb ntdll.dll+0x7edcb
  thread 7556 '': rip 0x00007fff60de3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000187f7c8 rbp 0x0000000000000000
--
   5/6841 Test #6098: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff72aa418e0 arg=0000000000000000 self=0000000000c97220
FATAL: abort() (SIGABRT) on thread 73156
    #0 0x00007fff3c0c1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007fff3c0c1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007fff5e5e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5e4fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5e4fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff72aa438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff60d92550 ntdll.dll+0x52550
5767/6841 Test #5780: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7744
    #0 0x00007fff3c0c1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007fff3c0c1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007fff5e5e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5e4fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5e4fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7295d180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff7295deb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007fff60d5bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007fff60d92500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7295d176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7295d2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff7295d13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7295d1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007fff5fe94f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007fff60dbedcb ntdll.dll+0x7edcb
  all threads:
  thread 7476 '': rip 0x00007fff60de3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014cf9e8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff60d4b77f ntdll.dll+0xb77f
      0x00007fff5fe94f80 KERNEL32.DLL+0x14f80
--
   3/6841 Test #5780: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
