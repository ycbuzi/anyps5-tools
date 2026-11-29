# #21464 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46239924030
head 4867ff7706 merged into main 1f56d72520 as 97020583b5; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1149s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7446; run 2: 99% tests passed, 4 tests failed out of 7446
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_sce_pthread_suspend
failed in one of the two runs only (not counted): windows_write_watch

## failure output
```
1159/7446 Test #1108: guest_sce_pthread_suspend .................................................................................................***Timeout  30.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1820 arg=00000000013ff6c0 self=0000000200000020
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e17f0 arg=00000000013ff6d0 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1820 arg=00000000013ff6a0 self=0000000200000020
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e17f0 arg=00000000013ff6b0 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1820 arg=00000000013ff640 self=0000000200000020
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=0000000200000560
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=0000000200000560
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=0000000200000560
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=0000000200000560
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=0000000200000560
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=0000000200000560
--
   5/7446 Test #1108: guest_sce_pthread_suspend .................................................................................................***Timeout  30.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1820 arg=00000000013ff6c0 self=0000000200000020
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e17f0 arg=00000000013ff6d0 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1820 arg=00000000013ff6a0 self=0000000200000020
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e17f0 arg=00000000013ff6b0 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1820 arg=00000000013ff640 self=0000000200000020
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=0000000200000560
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000001e0
[src/Thread.cpp:1081 RunThread] RunThread entry=0x7ff7804e1960 arg=00000000013ff650 self=00000002000003a0
6311/7446 Test #6329: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5152
    #0 0x00007ff9ac1e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9ac1e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9d0fd402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9d0e6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9d0e6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7c1b8182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7c1b8de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff9
```
