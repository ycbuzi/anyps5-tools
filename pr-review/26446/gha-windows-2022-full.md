# #26446 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45288594732
head d3a8483c27 merged into main 4119b501a1 as 1f1d955f15; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 967s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6819; run 2: 99% tests passed, 3 tests failed out of 6819
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6064/6819 Test #6077: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.02 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff78c3f18e0 arg=0000000000000000 self=000000000067a600
FATAL: abort() (SIGABRT) on thread 728
    #0 0x00007ffc72ec1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffc72ec1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffc95e5402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc95c0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc95c0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff78c3f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc98492550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff78c3f176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff78c3f1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff78c3f13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff78c3f1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc978a4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc984bedcb ntdll.dll+0x7edcb
  all threads:
  thread 5216 '': rip 0x00007ffc984e3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a8f958 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc9844b77f ntdll.dll+0xb77f
      0x00007ffc978a4f80 KERNEL32.DLL+0x14f80
      0x00007ffc984bedcb ntdll.dll+0x7edcb
  thread 5204 '': rip 0x00007ffc984e3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c8f658 rbp 0x0000000000000000
--
   5/6819 Test #6077: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 505 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff78c3f18e0 arg=0000000000000000 self=00000000013b3990
FATAL: abort() (SIGABRT) on thread 69968
    #0 0x00007ffc72ec1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffc72ec1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffc95e5402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc95c0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc95c0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff78c3f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc98492550 ntdll.dll+0x52550
5747/6819 Test #5760: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7152
    #0 0x00007ffc72ec1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffc72ec1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffc95e5402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc95c0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc95c0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c9ad180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff6c9adeb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffc9845bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffc98492500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff6c9ad176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff6c9ad2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff6c9ad13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff6c9ad1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffc978a4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffc984bedcb ntdll.dll+0x7edcb
  all threads:
  thread 1812 '': rip 0x00007ffc984e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016ffbf8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc9844b77f ntdll.dll+0xb77f
      0x00007ffc978a4f80 KERNEL32.DLL+0x14f80
--
   3/6819 Test #5760: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 71612
    #
```
