# #25477 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47129453188
head fbfc58ed82 merged into main c1593e4e1d as aa050294af; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 3039s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7534; run 2: 99% tests passed, 3 tests failed out of 7534
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6726/7534 Test #6747: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.56 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff72bf818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5704
    #0 0x00007ffd6a522398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffd6a5225a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffd8dcc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd8dbabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd8dbacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff72bf838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd90652550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff72bf8176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff72bf81da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff72bf813ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff72bf81080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffd8e804f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffd9067edcb ntdll.dll+0x7edcb
  all threads:
  thread 5568 '': rip 0x00007ffd906a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e5f758 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd9060b77f ntdll.dll+0xb77f
      0x00007ffd8e804f80 KERNEL32.DLL+0x14f80
      0x00007ffd9067edcb ntdll.dll+0x7edcb
      0x00007ffd9069ffb0 ntdll.dll+0x9ffb0
--
   5/7534 Test #6747: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff72bf818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122668
    #0 0x00007ffd6be52398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffd6be525a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffd8dcc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd8dbabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd8dbacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff72bf838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd90652550 ntdll.dll+0x52550
6396/7534 Test #6414: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5476
    #0 0x00007ffd6a522398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffd6a5225a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffd8dcc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd8dbabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd8dbacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7fbbd182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7fbbdde7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffd9061bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffd90652500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7fbbd176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7fbbd2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7fbbd13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7fbbd1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffd8e804f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffd9067edcb ntdll.dll+0x7edcb
  all threads:
  thread 772 '': rip 0x00007ffd906a3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014cf4a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd9060b77f ntdll.dll+0xb77f
      0x00007ffd8e804f80 KERNEL32.DLL+0x14f80
--
   3/7534 Test #6414: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.30 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 123152
    #0 0x00007ffd6be52398 libc.prx+0x4239
```
