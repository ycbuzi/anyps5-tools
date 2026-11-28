# #23081 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45120581717
head 02cba0daf3 merged into main a452afa446 as cddd99ee04; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1004s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6765; run 2: 99% tests passed, 3 tests failed out of 6765
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6010/6765 Test #6024: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.60 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7bd7518e0 arg=0000000000000000 self=000000000140c060
FATAL: abort() (SIGABRT) on thread 5228
    #0 0x00007ffa19111518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffa19111725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffa37bd402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa381abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa381acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7bd7538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa3a392550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7bd75176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7bd751da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7bd7513ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7bd751080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffa39664f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffa3a3bedcb ntdll.dll+0x7edcb
  all threads:
  thread 2168 '': rip 0x00007ffa3a3e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016ef5b8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa3a34b77f ntdll.dll+0xb77f
      0x00007ffa39664f80 KERNEL32.DLL+0x14f80
      0x00007ffa3a3bedcb ntdll.dll+0x7edcb
  thread 6336 '': rip 0x00007ffa3a3e3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001aefc08 rbp 0x0000000000000000
--
   5/6765 Test #6024: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7bd7518e0 arg=0000000000000000 self=000000000069f790
FATAL: abort() (SIGABRT) on thread 70916
    #0 0x00007ffa19111518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffa19111725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffa37bd402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa381abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa381acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7bd7538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa3a392550 ntdll.dll+0x52550
5695/6765 Test #5708: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5708
    #0 0x00007ffa19111518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffa19111725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffa37bd402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa381abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa381acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff61ebd180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff61ebdeb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffa3a35bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffa3a392500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff61ebd176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff61ebd2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff61ebd13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff61ebd1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffa39664f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffa3a3bedcb ntdll.dll+0x7edcb
    [rsp+0x13f0] 0x00007ffa3a393450 ntdll.dll+0x53450
    [rsp+0x1450] 0x00007ffa3a34314e ntdll.dll+0x314e
    [rsp+0x1560] 0x00007ffa3a346cb0 ntdll.dll+0x6cb0
    [rsp+0x1658] 0x00007ffa3a3a6cd0 ntdll.dll+0x66cd0
    [rsp+0x16d0] 0x00007ffa3a3a6cd0 ntdll.dll+0x66cd0
--
   3/6765 Test #5708: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found
```
