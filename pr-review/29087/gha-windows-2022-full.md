# #29087 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47514225910
head 2d0f2dad38 merged into main 6a4552660b as 39b2ac6d30; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1624s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7712; run 2: 99% tests passed, 4 tests failed out of 7712
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sandbox_certificate_race

## failure output
```
6897/7712 Test #6917: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.40 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 690 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff66e8c18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3000
    #0 0x00007ff93c292ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff93c292dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff96260402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff96246bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff96246cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff66e8c38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff964bd2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff66e8c176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff66e8c1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff66e8c13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff66e8c1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff963e64f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff964bfedcb ntdll.dll+0x7edcb
  all threads:
  thread 6720 '': rip 0x00007ff964c23ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012bf8d8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff964b8b77f ntdll.dll+0xb77f
      0x00007ff963e64f80 KERNEL32.DLL+0x14f80
      0x00007ff964bfedcb ntdll.dll+0x7edcb
  thread 5268 '': rip 0x00007ff964c23ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014bf988 rbp 0x0000000000000000
--
   5/7712 Test #6917: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.87 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 492 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff66e8c18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 123928
    #0 0x00007ff941f72ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff941f72dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff96260402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff96246bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff96246cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff66e8c38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff964bd2550 ntdll.dll+0x52550
6905/7712 Test #6861: guest_sandbox_certificate_race ............................................................................................   Passed   19.47 sec
          Start 6927: guest_nanosleep_timer_self_test
6906/7712 Test #6925: guest_socket_descriptor_flags .............................................................................................   Passed    0.16 sec
          Start 6928: guest_sleep_wake
6907/7712 Test #6926: guest_nanosleep ...........................................................................................................   Passed    0.31 sec
          Start 6929: guest_sleep_wake_coarse
6908/7712 Test #6929: guest_sleep_wake_coarse ...................................................................................................   Passed    0.21 sec
          Start 6930: windows_nested_wakeable_sleep
6909/7712 Test #6930: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 6931: guest_clock_pause
6910/7712 Test #6928: guest_sleep_wake ..........................................................................................................   Passed    0.48 sec
          Start 6932: guest_clock_pause_scaled
6911/7712 Test #6931: guest_clock_pause .........................................................................................................   Passed    0.33 sec
          Start 6933: guest_nanosleep_long_request
6912/7712 Test #6932: guest_clock_pause_scaled ..................................................................................................   Passed    0.35 sec
          Start 6937: guest_pthread_sem
6913/7712 Test #6923: guest_thread_cpu_clock ....................................................................................................   Passed    1.66 sec
          Start 6938: guest_pthread_cancel
6914/7712 Test #6937: guest_pthread_sem .........................................................................................................   Passed    0.43 sec
          Start 6939: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce
6915/7712 Test #6939: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce ....................................................................   Passed    0.16 sec
          Start 6940: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse
6916/7712 Test #6938: guest_pthread_cancel ......................................................................................................   Passed    0.43 sec
          Start 6941: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix
6917/7712 Test #6940: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse ...........................
```
