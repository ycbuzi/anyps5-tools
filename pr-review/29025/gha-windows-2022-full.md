# #29025 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47459064110
head 067471194f merged into main 7eb6507907 as f013fd29e1; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 4000s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7665; run 2: 99% tests passed, 3 tests failed out of 7665
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6850/7665 Test #6870: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.40 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 528 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7105d18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1832
    #0 0x00007ffedec62ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffedec62dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fff00b8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff0126bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff0126cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7105d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff03452550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7105d176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7105d1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7105d13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7105d1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff030a4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff0347edcb ntdll.dll+0x7edcb
  all threads:
  thread 6788 '': rip 0x00007fff034a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000152fb18 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff0340b77f ntdll.dll+0xb77f
      0x00007fff030a4f80 KERNEL32.DLL+0x14f80
      0x00007fff0347edcb ntdll.dll+0x7edcb
  thread 4268 '': rip 0x00007fff034a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000172f7e8 rbp 0x0000000000000000
--
   5/7665 Test #6870: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7105d18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 127756
    #0 0x00007ffedec62ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffedec62dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fff00b8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff0126bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff0126cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7105d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff03452550 ntdll.dll+0x52550
6517/7665 Test #6535: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5468
    #0 0x00007ffedec62ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffedec62dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fff00b8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff0126bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff0126cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff76ce6182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff76ce6de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007fff0341bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007fff03452500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff76ce6176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff76ce62258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff76ce613ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff76ce61080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007fff030a4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007fff0347edcb ntdll.dll+0x7edcb
  all threads:
  thread 7244 '': rip 0x00007fff034a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000145f648 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff0340b77f ntdll.dll+0xb77f
      0x00007fff030a4f80 KERNEL32.DLL+0x14f80
--
   3/7665 Test #6535: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
