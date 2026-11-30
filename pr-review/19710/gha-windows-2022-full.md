# #19710 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46485389277
head 643efc656d merged into main 76d0a4a7dc as e6819e5c3e; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1365s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7505; run 2: 99% tests passed, 5 tests failed out of 7505
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sandbox_certificate_race guest_webrtc_thread

## failure output
```
6699/7505 Test #6719: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6e65518e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2652
    #0 0x00007ffa48f61f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffa48f62125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa6ed4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa6f1abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa6f1acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e65538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa71812550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6e655176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6e6551da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6e65513ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6e6551080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffa70b44f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffa7183edcb ntdll.dll+0x7edcb
  all threads:
  thread 1332 '': rip 0x00007ffa71863ec4 ntdll.dll+0xa3ec4 rsp 0x000000000124f6b8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa717cb77f ntdll.dll+0xb77f
      0x00007ffa70b44f80 KERNEL32.DLL+0x14f80
      0x00007ffa7183edcb ntdll.dll+0x7edcb
  thread 5852 '': rip 0x00007ffa71863ec4 ntdll.dll+0xa3ec4 rsp 0x000000000144f708 rbp 0x0000000000000000
--
   5/7505 Test #6719: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.89 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6e65518e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 123364
    #0 0x00007ffa4aee1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffa4aee2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa6ed4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa6f1abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa6f1acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e65538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa71812550 ntdll.dll+0x52550
6706/7505 Test #6663: guest_sandbox_certificate_race ............................................................................................   Passed   18.10 sec
          Start 6728: guest_nanosleep
6707/7505 Test #6726: guest_kernel_clock ........................................................................................................   Passed    0.24 sec
          Start 6729: guest_nanosleep_timer_self_test
6708/7505 Test #6727: guest_socket_descriptor_flags .............................................................................................   Passed    0.25 sec
          Start 6730: guest_sleep_wake
6709/7505 Test #6728: guest_nanosleep ...........................................................................................................   Passed    0.29 sec
          Start 6731: guest_sleep_wake_coarse
6710/7505 Test #6731: guest_sleep_wake_coarse ...................................................................................................   Passed    0.22 sec
          Start 6732: windows_nested_wakeable_sleep
6711/7505 Test #6732: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 6733: guest_clock_pause
6712/7505 Test #6730: guest_sleep_wake ..........................................................................................................   Passed    0.53 sec
          Start 6734: guest_clock_pause_scaled
6713/7505 Test #6733: guest_clock_pause .........................................................................................................   Passed    0.36 sec
          Start 6735: guest_nanosleep_long_request
6714/7505 Test #6734: guest_clock_pause_scaled ..................................................................................................   Passed    0.36 sec
          Start 6739: guest_pthread_sem
6715/7505 Test #6725: guest_thread_cpu_clock ....................................................................................................   Passed    1.48 sec
          Start 6740: guest_pthread_cancel
6716/7505 Test #6739: guest_pthread_sem .........................................................................................................   Passed    0.39 sec
          Start 6741: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce
6717/7505 Test #6741: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce ....................................................................   Passed    0.15 sec
          Start 6742: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse
6718/7505 Test #6742: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse .............................................................   Pass
```
