# #26399 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45288594732
head adb345fa5c merged into main 4119b501a1 as ab95448e73; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1005s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 6818; run 2: 99% tests passed, 3 tests failed out of 6818
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sleep_wake

## failure output
```
6063/6818 Test #6077: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6205b18e0 arg=0000000000000000 self=00000000014b6be0
FATAL: abort() (SIGABRT) on thread 3968
    #0 0x00007ff9ad541518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff9ad541725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff9d294402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9d2cebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9d2cecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6205b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9d4ed2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6205b176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6205b1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6205b13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6205b1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9d4964f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9d4efedcb ntdll.dll+0x7edcb
  all threads:
  thread 2888 '': rip 0x00007ff9d4f23ec4 ntdll.dll+0xa3ec4 rsp 0x000000000179f9b8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9d4e8b77f ntdll.dll+0xb77f
      0x00007ff9d4964f80 KERNEL32.DLL+0x14f80
      0x00007ff9d4efedcb ntdll.dll+0x7edcb
  thread 3012 '': rip 0x00007ff9d4f23ec4 ntdll.dll+0xa3ec4 rsp 0x000000000199f458 rbp 0x0000000000000000
--
   6/6818 Test #6077: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 510 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6205b18e0 arg=0000000000000000 self=0000000000bdbff0
FATAL: abort() (SIGABRT) on thread 71240
    #0 0x00007ff9ad541518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff9ad541725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff9d294402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9d2cebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9d2cecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6205b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9d4ed2550 ntdll.dll+0x52550
6073/6818 Test #6088: guest_sleep_wake ..........................................................................................................Exit code 0xc0000409***Exception:   0.89 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
FATAL: abort() (SIGABRT) on thread 1888
    #0 0x00007ff9ad541518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff9ad541725 libc.prx+0x41725
    [rsp+0x18] 0x00007ff9ac69498c libkernel.prx+0x10498c
    [rsp+0x28] 0x00007ff9d294402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9d2cebb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ff9afd323dc libwinpthread-1.dll+0x23dc
    [rsp+0xb8] 0x00007ff9d2cecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d8a037bb guest_sleep_wake_tests.exe+0x37bb
    [rsp+0x108] 0x00007ff9d4ed2550 ntdll.dll+0x52550
    [rsp+0x208] 0x00007ff6d8a0176b guest_sleep_wake_tests.exe+0x176b
    [rsp+0x218] 0x00007ff6d8a01ab8 guest_sleep_wake_tests.exe+0x1ab8
    [rsp+0x248] 0x00007ff6d8a013ba guest_sleep_wake_tests.exe+0x13ba
    [rsp+0x2e8] 0x00007ff6d8a01080 guest_sleep_wake_tests.exe+0x1080
    [rsp+0x328] 0x00007ff9d4964f80 KERNEL32.DLL+0x14f80
    [rsp+0x358] 0x00007ff9d4efedcb ntdll.dll+0x7edcb
  all threads:
  thread 3528 '': rip 0x00007ff9d4f23ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c4faf8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9d4e8b77f ntdll.dll+0xb77f
      0x00007ff9d4964f80 KERNEL32.DLL+0x14f80
      0x00007ff9d4efedcb ntdll.dll+0x7edcb
--
   2/6818 Test #6088: guest_sleep_wake ..........................................................................................................   Passed    0.34 sec
          Start 3613: agc_shader_replay_requests
   3/6818 Test #3613: agc_shader_replay_requests ................................................................................................   Passed    0.09 sec
          Start 3920: guest_ces_wide_module
   4/6818 Test #5760: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.27 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZC
```
