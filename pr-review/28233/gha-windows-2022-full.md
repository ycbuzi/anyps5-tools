# #28233 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46254108751
head b26f305b9e merged into main 55106ef002 as 807c176b1d; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1249s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7444; run 2: 99% tests passed, 3 tests failed out of 7444
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6637/7444 Test #6658: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.53 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7af3f18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7464
    #0 0x00007ffee7c91f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffee7c92125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff0de8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff0e48bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff0e48cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7af3f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff10712550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7af3f176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7af3f1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7af3f13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7af3f1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff0e714f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff1073edcb ntdll.dll+0x7edcb
  all threads:
  thread 1780 '': rip 0x00007fff10763ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012cf838 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff106cb77f ntdll.dll+0xb77f
      0x00007fff0e714f80 KERNEL32.DLL+0x14f80
      0x00007fff1073edcb ntdll.dll+0x7edcb
  thread 5224 '': rip 0x00007fff10763ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014cfa18 rbp 0x0000000000000000
--
   5/7444 Test #6658: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7af3f18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 121608
    #0 0x00007ffeed931f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffeed932125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff0de8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff0e48bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff0e48cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7af3f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff10712550 ntdll.dll+0x52550
6309/7444 Test #6327: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 6200
    #0 0x00007ffee7c91f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffee7c92125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff0de8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff0e48bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff0e48cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6708a182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff6708ade7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007fff106dbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007fff10712500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff6708a176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff6708a2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6708a13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff6708a1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007fff0e714f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007fff1073edcb ntdll.dll+0x7edcb
  all threads:
  thread 7280 '': rip 0x00007fff10763ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000bdf9e8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff106cb77f ntdll.dll+0xb77f
      0x00007fff0e714f80 KERNEL32.DLL+0x14f80
--
   3/7444 Test #6327: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
