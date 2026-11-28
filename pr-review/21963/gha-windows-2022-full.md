# #21963 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45567747918
head e60ea38da2 merged into main bdd2c6fa94 as 978970844a; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2595s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6978; run 2: 99% tests passed, 3 tests failed out of 6978
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6211/6978 Test #6224: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7a99518e0 arg=0000000000000000 self=00000000006cc060
FATAL: abort() (SIGABRT) on thread 5752
    #0 0x00007fff34451c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007fff34451ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007fff5a14402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5a68bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5a68cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7a99538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff5ca72550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7a995176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7a9951da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7a99513ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7a9951080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff5abb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff5ca9edcb ntdll.dll+0x7edcb
  all threads:
  thread 5704 '': rip 0x00007fff5cac3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a7fa58 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff5ca2b77f ntdll.dll+0xb77f
      0x00007fff5abb4f80 KERNEL32.DLL+0x14f80
      0x00007fff5ca9edcb ntdll.dll+0x7edcb
  thread 7256 '': rip 0x00007fff5cac3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c7fbe8 rbp 0x0000000000000000
--
   5/6978 Test #6224: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.87 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7a99518e0 arg=0000000000000000 self=000000000117bc00
FATAL: abort() (SIGABRT) on thread 68956
    #0 0x00007fff34451c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007fff34451ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007fff5a14402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5a68bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5a68cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7a99538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff5ca72550 ntdll.dll+0x52550
5891/6978 Test #5904: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 2320
    #0 0x00007fff34451c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007fff34451ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007fff5a14402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5a68bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5a68cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff61ba2180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff61ba2eb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007fff5ca3bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007fff5ca72500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff61ba2176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff61ba22e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff61ba213ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff61ba21080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007fff5abb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007fff5ca9edcb ntdll.dll+0x7edcb
  all threads:
  thread 6128 '': rip 0x00007fff5cac3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016dfb08 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff5ca2b77f ntdll.dll+0xb77f
      0x00007fff5abb4f80 KERNEL32.DLL+0x14f80
--
   3/6978 Test #5904: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.22 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
