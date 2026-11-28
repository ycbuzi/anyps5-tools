# #10443 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45274235794
head 71dad17b46 merged into main 5ae28f2373 as 1e1731c917; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2662s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6815; run 2: 99% tests passed, 4 tests failed out of 6815
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sandbox_certificate_race

## failure output
```
6062/6815 Test #6074: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.64 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 488 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff685be18e0 arg=0000000000000000 self=0000000000d3c060
FATAL: abort() (SIGABRT) on thread 1840
    #0 0x00007ff97bf11518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff97bf11725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff9a0da402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a117bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a117cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff685be38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9a35f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff685be176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff685be1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff685be13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff685be1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9a1514f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9a361edcb ntdll.dll+0x7edcb
  all threads:
  thread 4008 '': rip 0x00007ff9a3643ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010efbf8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9a35ab77f ntdll.dll+0xb77f
      0x00007ff9a1514f80 KERNEL32.DLL+0x14f80
      0x00007ff9a361edcb ntdll.dll+0x7edcb
  thread 2876 '': rip 0x00007ff9a3643ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012ef8b8 rbp 0x0000000000000000
--
   5/6815 Test #6074: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 481 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff685be18e0 arg=0000000000000000 self=0000000000d96b50
FATAL: abort() (SIGABRT) on thread 71904
    #0 0x00007ff97e9f1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ff97e9f1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff9a0da402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9a117bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9a117cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff685be38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9a35f2550 ntdll.dll+0x52550
6069/6815 Test #6019: guest_sandbox_certificate_race ............................................................................................   Passed   17.98 sec
          Start 6086: guest_sleep_wake_coarse
6070/6815 Test #6080: guest_thread_cpu_clock ....................................................................................................   Passed    2.13 sec
          Start 6087: guest_clock_pause
6071/6815 Test #6086: guest_sleep_wake_coarse ...................................................................................................   Passed    0.20 sec
          Start 6088: guest_clock_pause_scaled
6072/6815 Test #6085: guest_sleep_wake ..........................................................................................................   Passed    0.34 sec
          Start 6089: guest_nanosleep_long_request
6073/6815 Test #6087: guest_clock_pause .........................................................................................................   Passed    0.35 sec
          Start 6093: guest_pthread_sem
6074/6815 Test #6088: guest_clock_pause_scaled ..................................................................................................   Passed    0.32 sec
          Start 6094: guest_pthread_cancel
6075/6815 Test #6093: guest_pthread_sem .........................................................................................................   Passed    0.37 sec
          Start 6095: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce
6076/6815 Test #6094: guest_pthread_cancel ......................................................................................................   Passed    0.42 sec
          Start 6096: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse
6077/6815 Test #6095: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce ....................................................................   Passed    0.15 sec
          Start 6097: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix
6078/6815 Test #6096: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse .............................................................   Passed    0.15 sec
          Start 6098: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix_coarse
6079/6815 Test #6097: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix ..................................................................   Passed    0.17 sec
          Start 6099: guest_pthread_cancel_inactive_wait_cleanup_timed_sce
6080/6815 Test #6098: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix_coarse ...........................................................   Passed    0.15 sec
          Start 6100: guest_pthread_cancel_inactive_wait_cleanup_timed_sce_coarse
6081/6815 Test #6099: guest_pt
```
