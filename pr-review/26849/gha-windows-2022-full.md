# #26849 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45517695820
head e7717d4318 merged into main fc54d18d8d as 29331d1035; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 683s, failed targets 0; run 1: 99% tests passed, 68 tests failed out of 6957; run 2: 99% tests passed, 69 tests failed out of 6957
failing on main too: guest_icu_utf_conversions video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
6191/6957 Test #6205: guest_cpu_time_clocks .....................................................................................................   Passed    1.23 sec
          Start 6208: guest_kernel_convert_time
6192/6957 Test #6207: guest_freebsd_clocks ......................................................................................................   Passed    0.85 sec
          Start 6209: guest_kernel_sys_time
6193/6957 Test #6208: guest_kernel_convert_time .................................................................................................   Passed    0.36 sec
          Start 6210: guest_kernel_gettimeofday
6194/6957 Test #6204: guest_getitimer ...........................................................................................................   Passed    1.68 sec
6195/6957 Test #6209: guest_kernel_sys_time .....................................................................................................   Passed    0.31 sec
          Start 6211: guest_thread_cpu_clock
          Start 6212: guest_kernel_clock
6196/6957 Test #6212: guest_kernel_clock ........................................................................................................   Passed    0.47 sec
          Start 6213: guest_socket_descriptor_flags
6197/6957 Test #6210: guest_kernel_gettimeofday .................................................................................................   Passed    0.53 sec
          Start 6214: guest_nanosleep
6198/6957 Test #6213: guest_socket_descriptor_flags .............................................................................................   Passed    0.71 sec
          Start 6215: guest_nanosleep_timer_self_test
6199/6957 Test #6214: guest_nanosleep ...........................................................................................................   Passed    0.95 sec
          Start 6216: guest_sleep_wake
6200/6957 Test #6211: guest_thread_cpu_clock ....................................................................................................   Passed    2.58 sec
          Start 6217: guest_sleep_wake_coarse
6201/6957 Test #6217: guest_sleep_wake_coarse ...................................................................................................   Passed    0.70 sec
          Start 6218: guest_clock_pause
6202/6957 Test #6216: guest_sleep_wake ..........................................................................................................   Passed    1.82 sec
          Start 6219: guest_clock_pause_scaled
6203/6957 Test #6150: guest_sandbox_certificate_race ............................................................................................   Passed   18.44 sec
          Start 6220: guest_nanosleep_long_request
--
 567/6957 Test #6205: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff687a118e0 arg=0000000000000000 self=00000000011c4900
FATAL: abort() (SIGABRT) on thread 55704
    #0 0x00007ffb13731dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb13731fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffb376c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb37a6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb37a6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff687a138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb39d72550 ntdll.dll+0x52550
4371/6957 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4387: guest_job_manager_failures
4372/6957 Test #4385: guest_job_manager_profiler_gpu ............................................................................................***Skipped   0.24 sec
          Start 4388: guest_job_manager_registration
4373/6957 Test #4386: guest_job_manager_compute_progress ........................................................................................   Passed    0.22 sec
          Start 4389: guest_job_manager_memory
4374/6957 Test #4389: guest_job_manager_memory ..................................................................................................   Passed    0.11 sec
          Start 4390: guest_job_manager_owned_state
4375/6957 Test #4387: guest_job_manager_failures ................................................................................................   Passed    0.29 sec
          Start 4391: guest_job_manager_validation
4376/6957 Test #4388: guest_job_manager_registration ............................................................................................   Passed    0.27 sec
          Start 4392: guest_job_manager_dispatch
4377/6957 Test #4384: guest_job_manager_profiler ................................................................................................   Passed    0.58 sec
          Start 4393: guest_job_manager_ordering
4378/6957 Test #4390: guest_job_manager_owned_state ...
```
