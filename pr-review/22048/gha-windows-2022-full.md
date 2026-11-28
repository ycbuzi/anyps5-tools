# #22048 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45336464851
head 19b89e9aac merged into main 61ab0babb5 as 6dec4ad160; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1147s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6841; run 2: 99% tests passed, 3 tests failed out of 6841
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6086/6841 Test #6098: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.42 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 1000 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7fe4918e0 arg=0000000000000000 self=0000000001490880
FATAL: abort() (SIGABRT) on thread 5504
    #0 0x00007ffebc001dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffebc001fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffede2b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffedea4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffedea4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7fe4938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffee0d52550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7fe49176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7fe491da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7fe4913ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7fe491080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffedec14f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffee0d7edcb ntdll.dll+0x7edcb
  all threads:
  thread 832 '': rip 0x00007ffee0da3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000185f5e8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffee0d0b77f ntdll.dll+0xb77f
      0x00007ffedec14f80 KERNEL32.DLL+0x14f80
      0x00007ffee0d7edcb ntdll.dll+0x7edcb
  thread 5716 '': rip 0x00007ffee0da3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001a5f868 rbp 0x0000000000000000
--
   5/6841 Test #6098: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7fe4918e0 arg=0000000000000000 self=0000000000992060
FATAL: abort() (SIGABRT) on thread 73468
    #0 0x00007ffebc001dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffebc001fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffede2b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffedea4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffedea4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7fe4938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffee0d52550 ntdll.dll+0x52550
5767/6841 Test #5780: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 3712
    #0 0x00007ffebc001dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffebc001fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffede2b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffedea4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffedea4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7c76d180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff7c76deb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffee0d1bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffee0d52500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7c76d176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7c76d2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff7c76d13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7c76d1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffedec14f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffee0d7edcb ntdll.dll+0x7edcb
  all threads:
  thread 6020 '': rip 0x00007ffee0da3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000009cf978 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffee0d0b77f ntdll.dll+0xb77f
      0x00007ffedec14f80 KERNEL32.DLL+0x14f80
--
   3/6841 Test #5780: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
