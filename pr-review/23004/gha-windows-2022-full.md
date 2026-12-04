# #23004 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47288746963
head 7384a5b5aa merged into main 6d99b6a9f2 as 1d65300b77; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 4178s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7634; run 2: 99% tests passed, 3 tests failed out of 7634
failing on main too: guest_cpu_time_clocks guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_driver_satomic_translation

## failure output
```
3691/7634 Test #3676: agc_driver_satomic_translation ............................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff7a27901ff
terminate called after throwing an instance of 'std::runtime_error'
  what():  s_atomic: s_atomic_umax did not write the returned value
FATAL: abort() (SIGABRT) on thread 5620
    #0 0x00007fffa87d2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffa87d2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fffccb6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffccf3bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007fffcf2da8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff7a27901ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0xb8] 0x00007fffccf3cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff7a27901ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0xe8] 0x00007fffa88ce442 libc.prx+0x13e442
    [rsp+0x138] 0x00007fffa88ce400 libc.prx+0x13e400
    [rsp+0x148] 0x00007fffa88c81ec libc.prx+0x1381ec
    [rsp+0x150] 0x00007ff7a27901ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x168] 0x00007ff7a27901ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x178] 0x00007fffa88d9503 libc.prx+0x149503
    [rsp+0x190] 0x00007ff7a27901ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x278] 0x00007fffa88daa8e libc.prx+0x14aa8e
    [rsp+0x2a8] 0x00007ff7a27901ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x338] 0x00007ff7a2702477 agc_driver_satomic_translation_tests.exe+0x2477
    [rsp+0x888] 0x00007fffcf2f4a00 ntdll.dll+0x34a00
    [rsp+0xc08] 0x00007ff7a279090b agc_driver_satomic_translation_tests.exe+0x9090b
--
   1/7634 Test #3676: agc_driver_satomic_translation ............................................................................................Exit code 0xc0000409***Exception:   0.23 sec
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff7a27901ff
terminate called after throwing an instance of 'std::runtime_error'
  what():  s_atomic: s_atomic_umax did not write the returned value
FATAL: abort() (SIGABRT) on thread 123764
    #0 0x00007fffa87d2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffa87d2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fffccb6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffccf3bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007fffcf2da8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff7a27901ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0xb8] 0x00007fffccf3cad1 ucrtbase.dll+0x7cad1
6823/7634 Test #6843: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.41 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7fd0118e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1204
    #0 0x00007fffac322ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffac322dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fffccb6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffccf3bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffccf3cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7fd0138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fffcf312550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7fd01176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7fd011da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7fd0113ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7fd011080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fffce824f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fffcf33edcb ntdll.dll+0x7edcb
  all threads:
  thread 6644 '': rip 0x00007fffcf363ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e8fc18 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffcf2cb77f ntdll.dll+0xb77f
      0x00007fffce824f80 KERNEL32.DLL+0x14f80
      0x00007fffcf33edcb ntdll.dll+0x7edcb
  thread 5200 '': rip 0x00007fffcf363ec4 ntdll.dll+0xa3ec4 rsp 0x000000000108fac8 rbp 0x0000000000000000
--
   6/7634 Test #6843: guest_cpu_time_clocks .....................................................................................................   Passed    0.90 sec
          Start 4451: guest_ces_unicode_module
   7/7634 Test #1144: guest_kernel_sys_ksem .....................................................................................................   Passed    5.64 sec
          Start 4450: guest_ces_unicode
   8/7634 Test #4451: guest_ces_unicode_module ..................................................................................................   Passed   55.13 sec
          Start 2977: agc_graphics_profile_draw
   9/7634 Test #4450: guest_ces_unicode .........................................................................................................   Passed   56.76 sec
          Start 2988: agc_driver_graphics
  10/7634 Test #4454: guest_ces_wide ............................................................................................................   Passed   65.25 sec
          Start 7065: guest_file_vector
  11/7634 Test #4455: guest_ces_wide_module .....................................................................................................   Passed   65.47 sec
          Start 6895: guest_pthread_mutex_contention
  12/7634 Test #6895: guest_pthread_mutex_contention ...............
```
