# #25785 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46878094110
head ccf8bfc872 merged into main fc294cbbb5 as 19b7f46be8; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1064s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7499; run 2: 99% tests passed, 4 tests failed out of 7499
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sandbox_certificate_race

## failure output
```
6694/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.67 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6819118e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 8092
    #0 0x00007ff9a9d71f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9a9d72125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9cdc7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9cdabbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9cdabcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6819138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9d0232550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff68191176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff681911da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6819113ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff681911080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9ce784f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9d025edcb ntdll.dll+0x7edcb
  all threads:
  thread 5016 '': rip 0x00007ff9d0283ec4 ntdll.dll+0xa3ec4 rsp 0x000000000092f608 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9d01eb77f ntdll.dll+0xb77f
      0x00007ff9ce784f80 KERNEL32.DLL+0x14f80
      0x00007ff9d025edcb ntdll.dll+0x7edcb
  thread 5236 '': rip 0x00007ff9d0283ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000b2f4c8 rbp 0x0000000000000000
--
   5/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6819118e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122172
    #0 0x00007ff9a9d71f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9a9d72125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9cdc7402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9cdabbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9cdabcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6819138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9d0232550 ntdll.dll+0x52550
6698/7499 Test #6657: guest_sandbox_certificate_race ............................................................................................   Passed   18.79 sec
          Start 6720: guest_kernel_clock
6699/7499 Test #6718: guest_kernel_gettimeofday .................................................................................................   Passed    0.27 sec
          Start 6721: guest_socket_descriptor_flags
6700/7499 Test #6720: guest_kernel_clock ........................................................................................................   Passed    0.26 sec
          Start 6722: guest_nanosleep
6701/7499 Test #6721: guest_socket_descriptor_flags .............................................................................................   Passed    0.12 sec
          Start 6723: guest_nanosleep_timer_self_test
6702/7499 Test #6715: guest_freebsd_clocks ......................................................................................................   Passed    0.86 sec
          Start 6724: guest_sleep_wake
6703/7499 Test #6722: guest_nanosleep ...........................................................................................................   Passed    0.26 sec
          Start 6725: guest_sleep_wake_coarse
6704/7499 Test #6725: guest_sleep_wake_coarse ...................................................................................................   Passed    0.21 sec
          Start 6726: windows_nested_wakeable_sleep
6705/7499 Test #6726: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 6727: guest_clock_pause
6706/7499 Test #6724: guest_sleep_wake ..........................................................................................................   Passed    0.49 sec
          Start 6728: guest_clock_pause_scaled
6707/7499 Test #6727: guest_clock_pause .........................................................................................................   Passed    0.34 sec
          Start 6729: guest_nanosleep_long_request
6708/7499 Test #6728: guest_clock_pause_scaled ..................................................................................................   Passed    0.33 sec
          Start 6733: guest_pthread_sem
6709/7499 Test #6719: guest_thread_cpu_clock ....................................................................................................   Passed    1.53 sec
          Start 6734: guest_pthread_cancel
6710/7499 Test #6733: guest_pthread_sem .........................................................................................................   Passed    0.40 sec
          Start 6735: guest_pthread_cancel_inactive_w
```
