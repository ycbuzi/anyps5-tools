# #23243 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45567747918
head 6c609c8254 merged into main bdd2c6fa94 as 4df365b789; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 3503s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6980; run 2: 99% tests passed, 3 tests failed out of 6980
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6212/6980 Test #6226: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.68 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff79c1818e0 arg=0000000000000000 self=0000000000b5c060
FATAL: abort() (SIGABRT) on thread 6436
    #0 0x00007ffc0d321c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffc0d321ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffc31ee402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc323abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc323acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff79c1838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc346f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff79c18176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff79c181da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff79c1813ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff79c181080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc32f84f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc3471edcb ntdll.dll+0x7edcb
  all threads:
  thread 5240 '': rip 0x00007ffc34743ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e6f708 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc346ab77f ntdll.dll+0xb77f
      0x00007ffc32f84f80 KERNEL32.DLL+0x14f80
      0x00007ffc3471edcb ntdll.dll+0x7edcb
  thread 6620 '': rip 0x00007ffc34743ec4 ntdll.dll+0xa3ec4 rsp 0x000000000139f768 rbp 0x0000000000000000
--
   5/6980 Test #6226: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff79c1818e0 arg=0000000000000000 self=00000000012452c0
FATAL: abort() (SIGABRT) on thread 76420
    #0 0x00007ffc0bd51c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffc0bd51ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffc31ee402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc323abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc323acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff79c1838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc346f2550 ntdll.dll+0x52550
5893/6980 Test #5906: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 4488
    #0 0x00007ffc01611c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ffc01611ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffc31ee402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc323abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc323acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff75c61180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff75c61eb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffc346bbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffc346f2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff75c61176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff75c612e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff75c6113ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff75c611080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffc32f84f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffc3471edcb ntdll.dll+0x7edcb
  all threads:
  thread 8040 '': rip 0x00007ffc34743ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018df9a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc346ab77f ntdll.dll+0xb77f
      0x00007ffc32f84f80 KERNEL32.DLL+0x14f80
--
   3/6980 Test #5906: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 504 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
