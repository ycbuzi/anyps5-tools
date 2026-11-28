# #27102 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45549817725
head b63167f33c merged into main a39b73ebe0 as 32468cac30; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1472s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6971; run 2: 99% tests passed, 3 tests failed out of 6971
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6203/6971 Test #6217: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7594f18e0 arg=0000000000000000 self=000000000150c060
FATAL: abort() (SIGABRT) on thread 5948
    #0 0x00007ffcb5541c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffcb5541ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffcd8df402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcd8a2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcd8a2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7594f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcdb4d2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7594f176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7594f1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7594f13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7594f1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffcd9394f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffcdb4fedcb ntdll.dll+0x7edcb
  all threads:
  thread 1464 '': rip 0x00007ffcdb523ec4 ntdll.dll+0xa3ec4 rsp 0x00000000017ef978 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcdb48b77f ntdll.dll+0xb77f
      0x00007ffcd9394f80 KERNEL32.DLL+0x14f80
      0x00007ffcdb4fedcb ntdll.dll+0x7edcb
  thread 1968 '': rip 0x00007ffcdb523ec4 ntdll.dll+0xa3ec4 rsp 0x00000000019efb38 rbp 0x0000000000000000
--
   5/6971 Test #6217: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7594f18e0 arg=0000000000000000 self=0000000000db7250
FATAL: abort() (SIGABRT) on thread 69616
    #0 0x00007ffcb52f1c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffcb52f1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffcd8df402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcd8a2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcd8a2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7594f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcdb4d2550 ntdll.dll+0x52550
5884/6971 Test #5897: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 3272
    #0 0x00007ffcb5541c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffcb5541ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffcd8df402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcd8a2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcd8a2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff75e7d180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff75e7deb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffcdb49bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffcdb4d2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff75e7d176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff75e7d2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff75e7d13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff75e7d1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffcd9394f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffcdb4fedcb ntdll.dll+0x7edcb
  all threads:
  thread 5068 '': rip 0x00007ffcdb523ec4 ntdll.dll+0xa3ec4 rsp 0x000000000159f708 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcdb48b77f ntdll.dll+0xb77f
      0x00007ffcd9394f80 KERNEL32.DLL+0x14f80
--
   3/6971 Test #5897: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
