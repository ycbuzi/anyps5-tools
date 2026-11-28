# #7689 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45402957619
head 75e1ccb8be merged into main 65d2b38d8c as 9de0ba7f20; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2218s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6899; run 2: 99% tests passed, 3 tests failed out of 6899
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6139/6899 Test #6153: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.09 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff69b5718e0 arg=0000000000000000 self=0000000000efbe90
FATAL: abort() (SIGABRT) on thread 5084
    #0 0x00007ffcd2bb1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffcd2bb1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffcf6f6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcf766bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcf766cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff69b5738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcf9852550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff69b57176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff69b571da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff69b5713ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff69b571080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffcf8554f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffcf987edcb ntdll.dll+0x7edcb
  all threads:
  thread 1724 '': rip 0x00007ffcf98a3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000011dfab8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcf980b77f ntdll.dll+0xb77f
      0x00007ffcf8554f80 KERNEL32.DLL+0x14f80
      0x00007ffcf987edcb ntdll.dll+0x7edcb
  thread 6100 '': rip 0x00007ffcf98a3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000013dfbf8 rbp 0x0000000000000000
--
   5/6899 Test #6153: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.95 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff69b5718e0 arg=0000000000000000 self=0000000000f54090
FATAL: abort() (SIGABRT) on thread 71660
    #0 0x00007ffcd2bb1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffcd2bb1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffcf6f6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcf766bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcf766cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff69b5738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcf9852550 ntdll.dll+0x52550
5822/6899 Test #5835: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.13 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 2004
    #0 0x00007ffcd2bb1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffcd2bb1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffcf6f6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcf766bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcf766cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff773ea180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff773eaeb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffcf981bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffcf9852500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff773ea176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff773ea2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff773ea13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff773ea1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffcf8554f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffcf987edcb ntdll.dll+0x7edcb
  all threads:
  thread 5372 '': rip 0x00007ffcf98a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000edf678 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcf980b77f ntdll.dll+0xb77f
      0x00007ffcf8554f80 KERNEL32.DLL+0x14f80
--
   3/6899 Test #5835: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.30 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
