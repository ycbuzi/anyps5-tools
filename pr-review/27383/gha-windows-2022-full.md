# #27383 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47083020700
head 77a7997993 merged into main 6bca7f558a as a31fba2c27; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1425s, failed targets 0; run 1: 99% tests passed, 68 tests failed out of 7523; run 2: 99% tests passed, 68 tests failed out of 7523
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
6716/7523 Test #6736: guest_cpu_time_clocks .....................................................................................................   Passed    1.35 sec
          Start 6738: guest_freebsd_clocks
6717/7523 Test #6737: guest_usleep ..............................................................................................................   Passed    0.43 sec
          Start 6739: guest_kernel_convert_time
6718/7523 Test #6723: guest_pthread_final_release_race ..........................................................................................   Passed    5.48 sec
          Start 6740: guest_kernel_sys_time
6719/7523 Test #6739: guest_kernel_convert_time .................................................................................................   Passed    0.17 sec
          Start 6741: guest_kernel_gettimeofday
6720/7523 Test #6740: guest_kernel_sys_time .....................................................................................................   Passed    0.52 sec
          Start 6742: guest_thread_cpu_clock
6721/7523 Test #6738: guest_freebsd_clocks ......................................................................................................   Passed    1.07 sec
          Start 6743: guest_kernel_clock
6722/7523 Test #6743: guest_kernel_clock ........................................................................................................   Passed    0.22 sec
          Start 6744: guest_socket_descriptor_flags
6723/7523 Test #6741: guest_kernel_gettimeofday .................................................................................................   Passed    0.93 sec
          Start 6745: guest_nanosleep
6724/7523 Test #6744: guest_socket_descriptor_flags .............................................................................................   Passed    0.62 sec
          Start 6746: guest_nanosleep_timer_self_test
6725/7523 Test #6745: guest_nanosleep ...........................................................................................................   Passed    0.90 sec
          Start 6747: guest_sleep_wake
6726/7523 Test #6680: guest_sandbox_certificate_race ............................................................................................   Passed   18.09 sec
          Start 6748: guest_sleep_wake_coarse
6727/7523 Test #6748: guest_sleep_wake_coarse ...................................................................................................   Passed    0.22 sec
          Start 6749: windows_nested_wakeable_sleep
6728/7523 Test #6749: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 6750: guest_clock_pause
--
 555/7523 Test #6736: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6cb9118e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 119452
    #0 0x00007fff17582398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007fff175825a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007fff3d62402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff3db2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff3db2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6cb9138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff3fe32550 ntdll.dll+0x52550
1155/7523 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.07 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1157: test_thread_local_destructors
1156/7523 Test #1138: guest_rudp_poll ...........................................................................................................   Passed    6.79 sec
          Start 1158: test_thread_local_destructors_shard_1
1157/7523 Test #1155: host_thread_mxcsr .........................................................................................................   Passed   10.25 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7523 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed   10.14 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7523 Test #1157: test_thread_local_destructors .............................................................................................   Passed   16.59 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7523 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7523 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.12 sec
          Start 1163: guest
```
