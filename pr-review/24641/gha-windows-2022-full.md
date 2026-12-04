# #24641 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47363437187
head 91d7f46e35 merged into main 7e4db5636e as 6a4747e061; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 907s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7628; run 2: 99% tests passed, 3 tests failed out of 7628
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_kernel_clock

## failure output
```
6825/7628 Test #6843: guest_kernel_clock ........................................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
FATAL: abort() (SIGABRT) on thread 6664
    #0 0x00007ffba2dd2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffba2dd2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffbc8d6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbc91abb04 ucrtbase.dll+0x7bb04
    [rsp+0x48] 0x00007ffbc9148670 ucrtbase.dll+0x18670
    [rsp+0xb0] 0x00007ffbc9148670 ucrtbase.dll+0x18670
    [rsp+0xb8] 0x00007ffbc91acad1 ucrtbase.dll+0x7cad1
    [rsp+0xc0] 0x00007ffbc9148601 ucrtbase.dll+0x18601
    [rsp+0xe8] 0x00007ff6bda3364a guest_kernel_clock_tests.exe+0x364a
    [rsp+0x328] 0x00007ff6bda3176b guest_kernel_clock_tests.exe+0x176b
    [rsp+0x338] 0x00007ff6bda31a88 guest_kernel_clock_tests.exe+0x1a88
    [rsp+0x368] 0x00007ff6bda313ba guest_kernel_clock_tests.exe+0x13ba
    [rsp+0x408] 0x00007ff6bda31080 guest_kernel_clock_tests.exe+0x1080
    [rsp+0x448] 0x00007ffbcaba4f80 KERNEL32.DLL+0x14f80
    [rsp+0x478] 0x00007ffbcb6bedcb ntdll.dll+0x7edcb
  all threads:
  thread 1468 '': rip 0x00007ffbcb6e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000017ef4d8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffbcb64b77f ntdll.dll+0xb77f
      0x00007ffbcaba4f80 KERNEL32.DLL+0x14f80
      0x00007ffbcb6bedcb ntdll.dll+0x7edcb
--
   3/7628 Test #6843: guest_kernel_clock ........................................................................................................Exit code 0xc0000409***Exception:   0.22 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 492 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
FATAL: abort() (SIGABRT) on thread 9548
    #0 0x00007ffba8002ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffba8002dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffbc8d6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbc91abb04 ucrtbase.dll+0x7bb04
    [rsp+0x48] 0x00007ffbc9148670 ucrtbase.dll+0x18670
    [rsp+0xb0] 0x00007ffbc9148670 ucrtbase.dll+0x18670
    [rsp+0xb8] 0x00007ffbc91acad1 ucrtbase.dll+0x7cad1
    [rsp+0xc0] 0x00007ffbc9148601 ucrtbase.dll+0x18601
6484/7628 Test #6502: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 1100
    #0 0x00007ffba48e2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffba48e2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffbc8d6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbc91abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffbc91acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6a0e5182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff6a0e5de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffbcb65bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffbcb692500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff6a0e5176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff6a0e52258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6a0e513ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff6a0e51080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffbcaba4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffbcb6bedcb ntdll.dll+0x7edcb
  all threads:
  thread 6796 '': rip 0x00007ffbcb6e3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000122f498 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffbcb64b77f ntdll.dll+0xb77f
      0x00007ffbcaba4f80 KERNEL32.DLL+0x14f80
--
   4/7628 Test #6502: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 8668
    #0 0x00007ffba8002ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffba8002dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffbc8d6402b KERNELBASE.dll+0x5402b
  
```
