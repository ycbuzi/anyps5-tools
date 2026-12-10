# #29002 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48608670497
head 6b3cc95113 merged into main 0f97b267fc as 33a21a73cd; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2196s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8448; run 2: 99% tests passed, 2 tests failed out of 8448
failing on main too: none
new failures: prx_thread_local_destructors
failed in one of the two runs only (not counted): guest_sandbox_certificate_race

## failure output
```
7587/8448 Test #7549: guest_sandbox_certificate_race ............................................................................................   Passed   18.06 sec
          Start 7611: guest_kernel_gettimeofday
7588/8448 Test #7609: guest_kernel_convert_time .................................................................................................   Passed    0.26 sec
          Start 7612: guest_thread_cpu_clock
7589/8448 Test #7610: guest_kernel_sys_time .....................................................................................................   Passed    0.26 sec
          Start 7613: guest_kernel_clock
7590/8448 Test #7611: guest_kernel_gettimeofday .................................................................................................   Passed    0.26 sec
          Start 7614: guest_socket_descriptor_flags
7591/8448 Test #7608: guest_freebsd_clocks ......................................................................................................   Passed    1.15 sec
          Start 7615: guest_nanosleep
7592/8448 Test #7613: guest_kernel_clock ........................................................................................................   Passed    0.25 sec
          Start 7616: guest_nanosleep_timer_self_test
7593/8448 Test #7614: guest_socket_descriptor_flags .............................................................................................   Passed    0.24 sec
          Start 7617: guest_sleep_wake
7594/8448 Test #7615: guest_nanosleep ...........................................................................................................   Passed    0.41 sec
          Start 7618: guest_sleep_wake_coarse
7595/8448 Test #7618: guest_sleep_wake_coarse ...................................................................................................   Passed    0.23 sec
          Start 7619: windows_nested_wakeable_sleep
7596/8448 Test #7619: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 7620: guest_clock_pause
7597/8448 Test #7617: guest_sleep_wake ..........................................................................................................   Passed    0.54 sec
          Start 7621: guest_clock_pause_scaled
7598/8448 Test #7620: guest_clock_pause .........................................................................................................   Passed    0.32 sec
          Start 7622: guest_nanosleep_long_request
7599/8448 Test #7621: guest_clock_pause_scaled ..................................................................................................   Passed    0.36 sec
          Start 7626: guest_pthread_sem
--
  15/8448 Test #7549: guest_sandbox_certificate_race ............................................................................................***Timeout  20.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 1461: test_thread_local_destructors_shard_1
  16/8448 Test #3455: agc_graphics_profile_draw .................................................................................................   Passed   29.40 sec
          Start  234: conventions_debt_fragments
  17/8448 Test #3469: agc_driver_graphics .......................................................................................................   Passed   28.63 sec
          Start  966: title_run
  18/8448 Test #1461: test_thread_local_destructors_shard_1 .....................................................................................   Passed   12.89 sec
          Start  392: pr_overlap_exports
  19/8448 Test  #226: conventions_git_errors ....................................................................................................   Passed   22.31 sec
          Start 5127: guest_ces_wide_module_shard_0
1874/8448 Test #1459: prx_thread_local_destructors ..............................................................................................***Failed   73.45 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAgcDriver.prx: __tls_init registers a thread_local destructor



          Start 1876: exception_personality
1875/8448 Test #1874: guest_exception_pointer ...................................................................................................   Passed    0.25 sec
          Start 1877: unwind_enclosing_function
1876/8448 Test #1875: guest_libc_doraise_system_error ...........................................................................................   Passed    0.23 sec
          Start 1878: guest_collate
1877/8448 Test #1876: exception_personality .....................................................................................................   Passed    0.24 sec
          Start 1879: application_heap_replacement
1878/8448 Test #1877: unwind_enclosing_function .................................................................................................   Passed    0.24 sec
          Start 1880: application_heap_invalid_metadata
1879/8448 Test #1878: guest_collate .............................................................................................................   Passed    0.24 sec
          Start 1881: application_heap_default
1880/8448 Test #1880: application_heap_invalid_metadata .......................................................................
```
