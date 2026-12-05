# #27164 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47431875697
head 81df5ebf3e merged into main c1580d03da as ed83509580; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 890s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7657; run 2: 99% tests passed, 3 tests failed out of 7657
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6841/7657 Test #6862: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 518 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6af0518e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1292
    #0 0x00007ffbee702ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffbee702dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffc12a7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc1298bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc1298cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6af0538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc151b2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6af05176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6af051da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6af0513ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6af051080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc14804f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc151dedcb ntdll.dll+0x7edcb
  all threads:
  thread 4204 '': rip 0x00007ffc15203ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016cf948 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc1516b77f ntdll.dll+0xb77f
      0x00007ffc14804f80 KERNEL32.DLL+0x14f80
      0x00007ffc151dedcb ntdll.dll+0x7edcb
  thread 2316 '': rip 0x00007ffc15203ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018cf9a8 rbp 0x0000000000000000
--
   5/7657 Test #6862: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 507 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6af0518e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 127436
    #0 0x00007ffbee822ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffbee822dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffc12a7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc1298bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc1298cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6af0538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc151b2550 ntdll.dll+0x52550
6509/7657 Test #6527: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.13 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7968
    #0 0x00007ffbee682ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffbee682dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffc12a7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc1298bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc1298cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7b07d182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7b07dde7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffc1517bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffc151b2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7b07d176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7b07d2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7b07d13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7b07d1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffc14804f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffc151dedcb ntdll.dll+0x7edcb
  all threads:
  thread 1784 '': rip 0x00007ffc15203ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000defb48 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc1516b77f ntdll.dll+0xb77f
      0x00007ffc14804f80 KERNEL32.DLL+0x14f80
--
   3/7657 Test #6527: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
