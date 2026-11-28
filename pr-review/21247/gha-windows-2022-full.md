# #21247 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45567747918
head 1d90f938e0 merged into main bdd2c6fa94 as 04f309ab56; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2728s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6977; run 2: 99% tests passed, 3 tests failed out of 6977
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6209/6977 Test #6223: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.42 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 598 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff687a818e0 arg=0000000000000000 self=00000000012cbb80
FATAL: abort() (SIGABRT) on thread 1664
    #0 0x00007ffa6f301c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffa6f301ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffa937a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa936bbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa936bcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff687a838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa95df2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff687a8176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff687a81da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff687a813ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff687a81080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffa93cb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffa95e1edcb ntdll.dll+0x7edcb
  all threads:
  thread 3336 '': rip 0x00007ffa95e43ec4 ntdll.dll+0xa3ec4 rsp 0x00000000015af538 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa95dab77f ntdll.dll+0xb77f
      0x00007ffa93cb4f80 KERNEL32.DLL+0x14f80
      0x00007ffa95e1edcb ntdll.dll+0x7edcb
  thread 5160 '': rip 0x00007ffa95e43ec4 ntdll.dll+0xa3ec4 rsp 0x00000000017af4a8 rbp 0x0000000000000000
--
   5/6977 Test #6223: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff687a818e0 arg=0000000000000000 self=0000000001290950
FATAL: abort() (SIGABRT) on thread 68544
    #0 0x00007ffa70c41c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffa70c41ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffa937a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa936bbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa936bcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff687a838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa95df2550 ntdll.dll+0x52550
5890/6977 Test #5903: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5828
    #0 0x00007ffa70fd1c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffa70fd1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffa937a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa936bbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa936bcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff78df5180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff78df5eb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffa95dbbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffa95df2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff78df5176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff78df52e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff78df513ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff78df51080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffa93cb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffa95e1edcb ntdll.dll+0x7edcb
  all threads:
  thread 5456 '': rip 0x00007ffa95e43ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c2f958 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa95dab77f ntdll.dll+0xb77f
      0x00007ffa93cb4f80 KERNEL32.DLL+0x14f80
--
   3/6977 Test #5903: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 491 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
