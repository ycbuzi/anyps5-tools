# #26575 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45336464851
head 1f4944ad47 merged into main 61ab0babb5 as d37c244a73; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1181s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6842; run 2: 99% tests passed, 3 tests failed out of 6842
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6085/6842 Test #6099: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.22 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff78d0b18e0 arg=0000000000000000 self=00000000010fc060
FATAL: abort() (SIGABRT) on thread 8024
    #0 0x00007fff10181dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007fff10181fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007fff34e4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff3528bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff3528cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff78d0b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff377f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff78d0b176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff78d0b1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff78d0b13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff78d0b1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff36054f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff3781edcb ntdll.dll+0x7edcb
  all threads:
  thread 6312 '': rip 0x00007fff37843ec4 ntdll.dll+0xa3ec4 rsp 0x00000000013df768 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff377ab77f ntdll.dll+0xb77f
      0x00007fff36054f80 KERNEL32.DLL+0x14f80
      0x00007fff3781edcb ntdll.dll+0x7edcb
  thread 3132 '': rip 0x00007fff37843ec4 ntdll.dll+0xa3ec4 rsp 0x0000000002d8fa28 rbp 0x0000000000000000
--
   5/6842 Test #6099: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff78d0b18e0 arg=0000000000000000 self=00000000012aef90
FATAL: abort() (SIGABRT) on thread 75964
    #0 0x00007fff0ee51dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007fff0ee51fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007fff34e4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff3528bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff3528cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff78d0b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff377f2550 ntdll.dll+0x52550
5768/6842 Test #5781: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5620
    #0 0x00007fff10181dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007fff10181fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007fff34e4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff3528bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff3528cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff61265180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff61265eb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007fff377bbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007fff377f2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff61265176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff612652e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff6126513ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff612651080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007fff36054f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007fff3781edcb ntdll.dll+0x7edcb
  all threads:
  thread 5560 '': rip 0x00007fff37843ec4 ntdll.dll+0xa3ec4 rsp 0x000000000149faf8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff377ab77f ntdll.dll+0xb77f
      0x00007fff36054f80 KERNEL32.DLL+0x14f80
--
   3/6842 Test #5781: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
