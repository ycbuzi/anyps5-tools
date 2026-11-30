# #26084 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46461643027
head 31e0c79cde merged into main 9a1d772cf1 as ab22781280; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1227s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7493; run 2: 99% tests passed, 3 tests failed out of 7493
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6686/7493 Test #6707: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7b64c18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1876
    #0 0x00007ff9c2b21f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9c2b22125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9e810402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9e854bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9e854cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7b64c38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9eabd2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7b64c176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7b64c1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7b64c13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7b64c1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9ea7c4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9eabfedcb ntdll.dll+0x7edcb
  all threads:
  thread 7220 '': rip 0x00007ff9eac23ec4 ntdll.dll+0xa3ec4 rsp 0x00000000017ef8a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9eab8b77f ntdll.dll+0xb77f
      0x00007ff9ea7c4f80 KERNEL32.DLL+0x14f80
      0x00007ff9eabfedcb ntdll.dll+0x7edcb
  thread 4824 '': rip 0x00007ff9eac23ec4 ntdll.dll+0xa3ec4 rsp 0x00000000031cfa68 rbp 0x0000000000000000
--
   5/7493 Test #6707: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.94 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7b64c18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122408
    #0 0x00007ff9c5d31f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9c5d32125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9e810402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9e854bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9e854cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7b64c38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9eabd2550 ntdll.dll+0x52550
6357/7493 Test #6375: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7840
    #0 0x00007ff9c28d1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9c28d2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9e810402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9e854bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9e854cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7b0ca182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7b0cade7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff9eab9bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff9eabd2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7b0ca176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7b0ca2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7b0ca13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7b0ca1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff9ea7c4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff9eabfedcb ntdll.dll+0x7edcb
    [rsp+0x18f0] 0x00007ff9eabd3450 ntdll.dll+0x53450
    [rsp+0x1950] 0x00007ff9eab8314e ntdll.dll+0x314e
    [rsp+0x1a60] 0x00007ff9eab86cb0 ntdll.dll+0x6cb0
    [rsp+0x1b58] 0x00007ff9eabe6cd0 ntdll.dll+0x66cd0
    [rsp+0x1bd0] 0x00007ff9eabe6cd0 ntdll.dll+0x66cd0
--
   3/7493 Test #6375: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be foun
```
