# #29210 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47583592470
head 91a6cc63c8 merged into main fcf49877e7 as 325463dde0; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 4275s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7938; run 2: 99% tests passed, 4 tests failed out of 7938
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_sandbox_certificate_race
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
7119/7938 Test #7141: guest_cpu_time_clocks .....................................................................................................   Passed    1.17 sec
          Start 7142: guest_usleep
7120/7938 Test #7140: guest_getitimer ...........................................................................................................   Passed    1.73 sec
7121/7938 Test #7142: guest_usleep ..............................................................................................................   Passed    0.49 sec
          Start 7143: guest_freebsd_clocks
          Start 7144: guest_kernel_convert_time
7122/7938 Test #7144: guest_kernel_convert_time .................................................................................................   Passed    0.42 sec
          Start 7145: guest_kernel_sys_time
7123/7938 Test #7145: guest_kernel_sys_time .....................................................................................................   Passed    0.51 sec
          Start 7146: guest_kernel_gettimeofday
7124/7938 Test #7143: guest_freebsd_clocks ......................................................................................................   Passed    1.09 sec
          Start 7147: guest_thread_cpu_clock
7125/7938 Test #7146: guest_kernel_gettimeofday .................................................................................................   Passed    0.36 sec
          Start 7148: guest_kernel_clock
7126/7938 Test #7128: guest_pthread_final_release_race ..........................................................................................   Passed    6.82 sec
          Start 7149: guest_socket_descriptor_flags
7127/7938 Test #7148: guest_kernel_clock ........................................................................................................   Passed    0.27 sec
          Start 7150: guest_nanosleep
7128/7938 Test #7149: guest_socket_descriptor_flags .............................................................................................   Passed    0.58 sec
          Start 7151: guest_nanosleep_timer_self_test
7129/7938 Test #7150: guest_nanosleep ...........................................................................................................   Passed    0.95 sec
          Start 7152: guest_sleep_wake
7130/7938 Test #7085: guest_sandbox_certificate_race ............................................................................................***Timeout  20.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

--
 670/7938 Test #7141: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.95 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1142 RunThread] RunThread entry=0x7ff6945518e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 22484
    #0 0x00007ffa24ba2c68 libc.prx+0x42c68
  stack return address candidates:
    [rsp+0x8] 0x00007ffa24ba2e95 libc.prx+0x42e95
    [rsp+0x28] 0x00007ffa433e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa43c0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa43c0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6945538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa45df2550 ntdll.dll+0x52550
7130/7938 Test #7085: guest_sandbox_certificate_race ............................................................................................***Timeout  20.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 7153: guest_sleep_wake_coarse
7131/7938 Test #7147: guest_thread_cpu_clock ....................................................................................................   Passed    2.15 sec
          Start 7154: windows_nested_wakeable_sleep
7132/7938 Test #7154: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 7155: guest_clock_pause
7133/7938 Test #7153: guest_sleep_wake_coarse ...................................................................................................   Passed    0.26 sec
          Start 7156: guest_clock_pause_scaled
7134/7938 Test #7152: guest_sleep_wake ..........................................................................................................   Passed    1.07 sec
          Start 7157: guest_nanosleep_long_request
7135/7938 Test #7155: guest_clock_pause .........................................................................................................   Passed    0.37 sec
          Start 7161: guest_pthread_sem
7136/7938 Test #7156: guest_clock_pause_scaled .......................................................................
```
