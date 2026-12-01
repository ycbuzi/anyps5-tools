# #28425 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46637589709
head 8b372a4e09 merged into main 184c5100c1 as 602e23b30a; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 873s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7497; run 2: 99% tests passed, 3 tests failed out of 7497
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6690/7497 Test #6711: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.48 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6e66018e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2104
    #0 0x00007ffc2f4e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc2f4e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc5050402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc5034bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc5034cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e66038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc52d72550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6e660176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6e6601da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6e66013ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6e6601080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc52154f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc52d9edcb ntdll.dll+0x7edcb
  all threads:
  thread 7572 '': rip 0x00007ffc52dc3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e3f728 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc52d2b77f ntdll.dll+0xb77f
      0x00007ffc52154f80 KERNEL32.DLL+0x14f80
      0x00007ffc52d9edcb ntdll.dll+0x7edcb
  thread 7776 '': rip 0x00007ffc52dc3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000123f538 rbp 0x0000000000000000
--
   5/7497 Test #6711: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.94 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6e66018e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 124524
    #0 0x00007ffc2fa71f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc2fa72125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc5050402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc5034bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc5034cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e66038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc52d72550 ntdll.dll+0x52550
6361/7497 Test #6379: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.13 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7060
    #0 0x00007ffc2f2c1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc2f2c2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc5050402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc5034bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc5034cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff62377182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff62377de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffc52d3bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffc52d72500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff62377176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff623772258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6237713ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff623771080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffc52154f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffc52d9edcb ntdll.dll+0x7edcb
  all threads:
  thread 2968 '': rip 0x00007ffc52dc3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000152fa68 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc52d2b77f ntdll.dll+0xb77f
      0x00007ffc52154f80 KERNEL32.DLL+0x14f80
--
   3/7497 Test #6379: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
