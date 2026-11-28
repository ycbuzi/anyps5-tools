# #26910 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head 76952d8733 merged into main 21940f44a5 as 63be1d6b1a; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1992s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6969; run 2: 99% tests passed, 2 tests failed out of 6969
failing on main too: none
new failures: guest_icu_utf_conversions
failed in one of the two runs only (not counted): guest_pthread_mutex_contention

## failure output
```
4291/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 550 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4307: guest_icu_utf32
4292/6969 Test #4307: guest_icu_utf32 ...........................................................................................................   Passed    0.05 sec
          Start 4308: guest_icu_java_utf8
4293/6969 Test #4308: guest_icu_java_utf8 .......................................................................................................   Passed    0.70 sec
          Start 4309: guest_icu_compare
4294/6969 Test #4309: guest_icu_compare .........................................................................................................   Passed    0.05 sec
          Start 4310: guest_icu_search
4295/6969 Test #4310: guest_icu_search ..........................................................................................................   Passed    0.07 sec
          Start 4311: guest_icu_character
4296/6969 Test #4311: guest_icu_character .......................................................................................................   Passed    0.05 sec
          Start 4312: guest_icu_time_zone_cache
4297/6969 Test #4312: guest_icu_time_zone_cache .................................................................................................   Passed    0.05 sec
          Start 4313: guest_icu_configuration
4298/6969 Test #4313: guest_icu_configuration ...................................................................................................   Passed    0.05 sec
          Start 4314: guest_icu_properties
4299/6969 Test #4314: guest_icu_properties ......................................................................................................   Passed    0.06 sec
          Start 4315: guest_icu_code_point_trie
4300/6969 Test #4306: guest_icu_comparisons .....................................................................................................   Passed    9.63 sec
          Start 4316: guest_icu_null_locale_turkish
4301/6969 Test #4316: guest_icu_null_locale_turkish .............................................................................................   Passed    0.05 sec
          Start 4317: guest_icu_null_locale_arabic
4302/6969 Test #4317: guest_icu_null_locale_arabic ..............................................................................................   Passed    0.06 sec
--
   3/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.02 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 534 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 2743: agc_driver_graphics
   4/6969 Test #2732: agc_graphics_profile_draw .................................................................................................   Passed   39.94 sec
          Start  223: test_registration
   5/6969 Test #2743: agc_driver_graphics .......................................................................................................   Passed   39.56 sec
          Start  235: rebase_verify_shard_2
   6/6969 Test  #223: test_registration .........................................................................................................   Passed   28.16 sec
          Start  233: rebase_verify
   7/6969 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   28.92 sec
          Start  234: rebase_verify_shard_1
6366/6969 Test #6267: guest_pthread_mutex_contention ............................................................................................   Passed   22.35 sec
          Start 6395: guest_socket_descriptors
6367/6969 Test #6395: guest_socket_descriptors ..................................................................................................   Passed    0.07 sec
          Start 6396: guest_kernel_socket_shutdown
6368/6969 Test #6396: guest_kernel_socket_shutdown ..............................................................................................   Passed    0.04 sec
          Start 6397: guest_host_streams
6369/6969 Test #6397: guest_host_streams ........................................................................................................   Passed    0.03 sec
          Start 6398: guest_socket_events
6370/6969 Test #6375: guest_select ..............................................................................................................   Passed    3.92 sec
          Start 6399: guest_socket_connect_listening
6371/6969 Test #6399: guest_socket_connect_listening ............................................................................................   Passed    0.06 sec
          Start 6400: guest_socket_msghdr_iov_bounds
6372/6969 Test #6400: guest_socket_msghdr_iov_bounds ............................................................................................   Passed    0.05 sec
          Start 6401: guest_socket_listen_backlog_bounds
6373/6969 Test #6401: guest_socket_listen_backlo
```
