# #28256 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46271466463
head 801b1e6a4d merged into main 6b222c7ccd as ad8437f1b7; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1258s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7460; run 2: 99% tests passed, 3 tests failed out of 7460
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6654/7460 Test #6674: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.44 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6f34918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6236
    #0 0x00007ffcfb6e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffcfb6e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd1f9a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd1feabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd1feacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6f34938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd22292550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6f349176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6f3491da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6f34913ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6f3491080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffd209f4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffd222bedcb ntdll.dll+0x7edcb
  all threads:
  thread 6104 '': rip 0x00007ffd222e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012afbe8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd2224b77f ntdll.dll+0xb77f
      0x00007ffd209f4f80 KERNEL32.DLL+0x14f80
      0x00007ffd222bedcb ntdll.dll+0x7edcb
  thread 5872 '': rip 0x00007ffd222e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014afc38 rbp 0x0000000000000000
--
   5/7460 Test #6674: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6f34918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 123016
    #0 0x00007ffcfba11f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffcfba12125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd1f9a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd1feabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd1feacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6f34938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd22292550 ntdll.dll+0x52550
6325/7460 Test #6343: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 3276
    #0 0x00007ffcfb6e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffcfb6e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd1f9a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd1feabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd1feacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff70ea9182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff70ea9de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffd2225bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffd22292500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff70ea9176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff70ea92258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff70ea913ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff70ea91080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffd209f4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffd222bedcb ntdll.dll+0x7edcb
  all threads:
  thread 4372 '': rip 0x00007ffd222e3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000170f5f8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd2224b77f ntdll.dll+0xb77f
      0x00007ffd209f4f80 KERNEL32.DLL+0x14f80
--
   3/7460 Test #6343: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGA
```
