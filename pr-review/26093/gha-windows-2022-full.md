# #26093 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45253606457
head 4541ed49af merged into main 47d328f1c4 as 8e36ac9270; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 894s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6810; run 2: 99% tests passed, 3 tests failed out of 6810
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6055/6810 Test #6069: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.98 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 505 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6d39118e0 arg=0000000000000000 self=000000000159ab20
FATAL: abort() (SIGABRT) on thread 3740
    #0 0x00007ffcb4a51518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffcb4a51725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffcd952402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcd98cbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcd98ccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d39138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcdbff2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6d391176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6d3911da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6d39113ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6d3911080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffcda614f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffcdc01edcb ntdll.dll+0x7edcb
  all threads:
  thread 3804 '': rip 0x00007ffcdc043ec4 ntdll.dll+0xa3ec4 rsp 0x000000000187fa78 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcdbfab77f ntdll.dll+0xb77f
      0x00007ffcda614f80 KERNEL32.DLL+0x14f80
      0x00007ffcdc01edcb ntdll.dll+0x7edcb
  thread 6724 '': rip 0x00007ffcdc043ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001a7f7d8 rbp 0x0000000000000000
--
   5/6810 Test #6069: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6d39118e0 arg=0000000000000000 self=000000000099f9f0
FATAL: abort() (SIGABRT) on thread 69556
    #0 0x00007ffcb4a51518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffcb4a51725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffcd952402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcd98cbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcd98ccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d39138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcdbff2550 ntdll.dll+0x52550
5739/6810 Test #5752: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 8056
    #0 0x00007ffcb4a51518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffcb4a51725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffcd952402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcd98cbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcd98ccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff68cee180a video_out_host_fullscreen_tests.exe+0x180a
    [rsp+0x118] 0x00007ff68ceeeb8b video_out_host_fullscreen_tests.exe+0xeb8b
    [rsp+0x238] 0x00007ffcdbfbbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffcdbff2500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff68cee176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff68cee2e88 video_out_host_fullscreen_tests.exe+0x2e88
    [rsp+0x528] 0x00007ff68cee13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff68cee1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffcda614f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffcdc01edcb ntdll.dll+0x7edcb
  all threads:
  thread 3188 '': rip 0x00007ffcdc043ec4 ntdll.dll+0xa3ec4 rsp 0x000000000185f668 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcdbfab77f ntdll.dll+0xb77f
      0x00007ffcda614f80 KERNEL32.DLL+0x14f80
--
   3/6810 Test #5752: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.32 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGAB
```
