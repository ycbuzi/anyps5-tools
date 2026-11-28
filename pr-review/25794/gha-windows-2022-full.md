# #25794 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45120581717
head 11887d32bc merged into main a452afa446 as 364e12fc60; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 975s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6765; run 2: 99% tests passed, 3 tests failed out of 6765
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6010/6765 Test #6024: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 492 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7974e18e0 arg=0000000000000000 self=0000000000cdc060
FATAL: abort() (SIGABRT) on thread 7244
    #0 0x00007ffd33321518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffd33321725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffd583b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd5889bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd5889cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7974e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd5ac92550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7974e176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7974e1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7974e13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7974e1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffd5a264f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffd5acbedcb ntdll.dll+0x7edcb
  all threads:
  thread 7612 '': rip 0x00007ffd5ace3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010bf908 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd5ac4b77f ntdll.dll+0xb77f
      0x00007ffd5a264f80 KERNEL32.DLL+0x14f80
      0x00007ffd5acbedcb ntdll.dll+0x7edcb
  thread 1088 '': rip 0x00007ffd5ace3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012bf448 rbp 0x0000000000000000
--
   5/6765 Test #6024: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7974e18e0 arg=0000000000000000 self=000000000128f800
FATAL: abort() (SIGABRT) on thread 71488
    #0 0x00007ffd33321518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffd33321725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffd583b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd5889bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd5889cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7974e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd5ac92550 ntdll.dll+0x52550
5695/6765 Test #5708: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 3048
    #0 0x00007ffd33321518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffd33321725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffd583b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd5889bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd5889cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff727bc180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff727bceb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffd5ac5bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffd5ac92500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff727bc176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff727bc2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff727bc13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff727bc1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffd5a264f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffd5acbedcb ntdll.dll+0x7edcb
  all threads:
  thread 1544 '': rip 0x00007ffd5ace3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000148f758 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd5ac4b77f ntdll.dll+0xb77f
      0x00007ffd5a264f80 KERNEL32.DLL+0x14f80
--
   3/6765 Test #5708: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
