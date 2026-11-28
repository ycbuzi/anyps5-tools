# #24434 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45336464851
head b2be8e76ad merged into main 61ab0babb5 as 5758373590; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1064s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 6842; run 2: 99% tests passed, 3 tests failed out of 6842
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sleep_wake

## failure output
```
6085/6842 Test #6099: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.50 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6d39318e0 arg=0000000000000000 self=000000000142e780
FATAL: abort() (SIGABRT) on thread 7684
    #0 0x00007ff982eb1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ff982eb1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ff9a37b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a34abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a34acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d39338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9a5f52550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6d393176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6d3931da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6d39313ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6d3931080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9a5354f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9a5f7edcb ntdll.dll+0x7edcb
  all threads:
  thread 4712 '': rip 0x00007ff9a5fa3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000170f958 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9a5f0b77f ntdll.dll+0xb77f
      0x00007ff9a5354f80 KERNEL32.DLL+0x14f80
      0x00007ff9a5f7edcb ntdll.dll+0x7edcb
  thread 5348 '': rip 0x00007ff9a5fa3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000190f978 rbp 0x0000000000000000
--
   6/6842 Test #6099: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.88 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6d39318e0 arg=0000000000000000 self=0000000000ad2200
FATAL: abort() (SIGABRT) on thread 65812
    #0 0x00007ff982c61dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ff982c61fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ff9a37b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a34abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a34acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d39338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9a5f52550 ntdll.dll+0x52550
6094/6842 Test #6110: guest_sleep_wake ..........................................................................................................Exit code 0xc0000409***Exception:   1.17 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
FATAL: abort() (SIGABRT) on thread 7020
    #0 0x00007ff982eb1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ff982eb1fe5 libc.prx+0x41fe5
    [rsp+0x18] 0x00007ff980dc4f4c libkernel.prx+0x104f4c
    [rsp+0x28] 0x00007ff9a37b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a34abb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ff9882523dc libwinpthread-1.dll+0x23dc
    [rsp+0xb8] 0x00007ff9a34acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6b5a037bb guest_sleep_wake_tests.exe+0x37bb
    [rsp+0x108] 0x00007ff9a5f52550 ntdll.dll+0x52550
    [rsp+0x208] 0x00007ff6b5a0176b guest_sleep_wake_tests.exe+0x176b
    [rsp+0x218] 0x00007ff6b5a01ab8 guest_sleep_wake_tests.exe+0x1ab8
    [rsp+0x248] 0x00007ff6b5a013ba guest_sleep_wake_tests.exe+0x13ba
    [rsp+0x2e8] 0x00007ff6b5a01080 guest_sleep_wake_tests.exe+0x1080
    [rsp+0x328] 0x00007ff9a5354f80 KERNEL32.DLL+0x14f80
    [rsp+0x358] 0x00007ff9a5f7edcb ntdll.dll+0x7edcb
  all threads:
  thread 1528 '': rip 0x00007ff9a5fa3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018cf998 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9a5f0b77f ntdll.dll+0xb77f
      0x00007ff9a5354f80 KERNEL32.DLL+0x14f80
      0x00007ff9a5f7edcb ntdll.dll+0x7edcb
--
   2/6842 Test #6110: guest_sleep_wake ..........................................................................................................   Passed    0.33 sec
          Start 3618: agc_shader_replay_requests
   3/6842 Test #5781: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window
```
