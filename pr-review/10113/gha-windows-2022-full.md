# #10113 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45274235794
head 86fc4fc9c2 merged into main 5ae28f2373 as 41fa361054; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2643s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6816; run 2: 99% tests passed, 4 tests failed out of 6816
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sandbox_certificate_race

## failure output
```
6061/6816 Test #6075: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.53 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6ff5218e0 arg=0000000000000000 self=0000000000c2c060
FATAL: abort() (SIGABRT) on thread 840
    #0 0x00007fff393a1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007fff393a1725 libc.prx+0x41725
    [rsp+0x28] 0x00007fff5da2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5ddcbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5ddccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6ff5238d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff5ffb2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6ff52176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6ff521da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6ff5213ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6ff521080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff5ec74f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff5ffdedcb ntdll.dll+0x7edcb
  all threads:
  thread 6304 '': rip 0x00007fff60003ec4 ntdll.dll+0xa3ec4 rsp 0x000000000102f938 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff5ff6b77f ntdll.dll+0xb77f
      0x00007fff5ec74f80 KERNEL32.DLL+0x14f80
      0x00007fff5ffdedcb ntdll.dll+0x7edcb
  thread 536 '': rip 0x00007fff60003ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012cf778 rbp 0x0000000000000000
--
   5/6816 Test #6075: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.88 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6ff5218e0 arg=0000000000000000 self=000000000066f790
FATAL: abort() (SIGABRT) on thread 73184
    #0 0x00007fff393a1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007fff393a1725 libc.prx+0x41725
    [rsp+0x28] 0x00007fff5da2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5ddcbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff5ddccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6ff5238d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff5ffb2550 ntdll.dll+0x52550
6075/6816 Test #6020: guest_sandbox_certificate_race ............................................................................................   Passed   18.43 sec
          Start 6095: guest_pthread_cancel
6076/6816 Test #6094: guest_pthread_sem .........................................................................................................   Passed    0.42 sec
          Start 6096: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce
6077/6816 Test #6095: guest_pthread_cancel ......................................................................................................   Passed    0.46 sec
          Start 6097: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse
6078/6816 Test #6096: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce ....................................................................   Passed    0.15 sec
          Start 6098: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix
6079/6816 Test #6097: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse .............................................................   Passed    0.14 sec
          Start 6099: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix_coarse
6080/6816 Test #6098: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix ..................................................................   Passed    0.18 sec
          Start 6100: guest_pthread_cancel_inactive_wait_cleanup_timed_sce
6081/6816 Test #6099: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix_coarse ...........................................................   Passed    0.18 sec
          Start 6101: guest_pthread_cancel_inactive_wait_cleanup_timed_sce_coarse
6082/6816 Test #6100: guest_pthread_cancel_inactive_wait_cleanup_timed_sce ......................................................................   Passed    0.16 sec
          Start 6102: guest_pthread_cancel_inactive_wait_cleanup_timed_posix
6083/6816 Test #6101: guest_pthread_cancel_inactive_wait_cleanup_timed_sce_coarse ...............................................................   Passed    0.14 sec
          Start 6103: guest_pthread_cancel_inactive_wait_cleanup_timed_posix_coarse
6084/6816 Test #6102: guest_pthread_cancel_inactive_wait_cleanup_timed_posix ....................................................................   Passed    0.14 sec
          Start 6104: guest_pthread_cancel_inactive_wait_destructor_untimed_sce
6085/6816 Test #6103: guest_pthread_cancel_inactive_wait_cleanup_timed_posix_coarse .............................................................   Passed    0.13 sec
          Start 6105: guest_pthread_cancel_inactive_wait_destructor_untimed_sce_coarse
6086/6816 Test #6104: guest_pthread_cancel_inactive_wait_destructor_untimed_sce ...............
```
