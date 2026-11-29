# #27700 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46254108751
head a8ca842b59 merged into main 55106ef002 as 920ffe59f5; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1292s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7445; run 2: 99% tests passed, 3 tests failed out of 7445
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6641/7445 Test #6659: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.76 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 1000 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7659618e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1536
    #0 0x00007ff9aedf1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9aedf2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9d4dc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9d548bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9d548cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7659638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9d76f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff76596176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff765961da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7659613ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff765961080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9d5fb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9d771edcb ntdll.dll+0x7edcb
  all threads:
  thread 2292 '': rip 0x00007ff9d7743ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012bf478 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9d76ab77f ntdll.dll+0xb77f
      0x00007ff9d5fb4f80 KERNEL32.DLL+0x14f80
      0x00007ff9d771edcb ntdll.dll+0x7edcb
  thread 2872 '': rip 0x00007ff9d7743ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014bf778 rbp 0x0000000000000000
--
   5/7445 Test #6659: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7659618e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 117000
    #0 0x00007ff9aff41f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9aff42125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9d4dc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9d548bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9d548cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7659638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9d76f2550 ntdll.dll+0x52550
6310/7445 Test #6328: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 6896
    #0 0x00007ff9aedf1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9aedf2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9d4dc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9d548bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9d548cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c2ef182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff6c2efde7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff9d76bbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff9d76f2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff6c2ef176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff6c2ef2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6c2ef13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff6c2ef1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ff9d5fb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ff9d771edcb ntdll.dll+0x7edcb
  all threads:
  thread 1708 '': rip 0x00007ff9d7743ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c3f558 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9d76ab77f ntdll.dll+0xb77f
      0x00007ff9d5fb4f80 KERNEL32.DLL+0x14f80
--
   3/7445 Test #6328: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.31 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 490 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could n
```
