# #28647 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47771503522
head badd19caab merged into main eec029f204 as 662f59a3eb; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 669s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8107; run 2: 99% tests passed, 1 tests failed out of 8107
failing on main too: none
new failures: guest_pthread_mutex_contention
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## failure output
```
1402/8107 Test #1389: guest_kernel_sys_ksem .....................................................................................................***Failed    6.09 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 193

          Start 1404: test_thread_local_destructors
1403/8107 Test #1385: guest_rudp_poll ...........................................................................................................   Passed    9.48 sec
          Start 1405: test_thread_local_destructors_shard_1
1404/8107 Test #1402: host_thread_mxcsr .........................................................................................................   Passed    8.82 sec
          Start 1406: test_thread_local_destructors_shard_2
1405/8107 Test #1405: test_thread_local_destructors_shard_1 .....................................................................................   Passed    8.15 sec
          Start 1407: test_thread_local_destructors_shard_3
1406/8107 Test #1403: prx_thread_local_destructors ..............................................................................................   Passed   15.38 sec
          Start 1408: thread_local_destructors_unusable_nm
1407/8107 Test #1408: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1409: guest_np_cpp_web_api_catalog_leaderboards
1408/8107 Test #1409: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.12 sec
          Start 1410: guest_np_cpp_web_api_intrusive_ptr
1409/8107 Test #1410: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.13 sec
          Start 1411: guest_np_cpp_web_api_friends
1410/8107 Test #1404: test_thread_local_destructors .............................................................................................   Passed   11.81 sec
          Start 1412: guest_np_cpp_web_api_signed_out
1411/8107 Test #1411: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.12 sec
          Start 1413: guest_np_cpp_web_api_offline
1412/8107 Test #1412: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.12 sec
          Start 1414: guest_np_cpp_web_api_matches
--
   3/8107 Test #1389: guest_kernel_sys_ksem .....................................................................................................   Passed    5.52 sec
          Start 3323: agc_driver_graphics
   4/8107 Test #3311: agc_graphics_profile_draw .................................................................................................   Passed   22.77 sec
          Start   41: progress_prs
   5/8107 Test #3323: agc_driver_graphics .......................................................................................................   Passed   22.47 sec
          Start  200: performance_bisect
   6/8107 Test   #41: progress_prs ..............................................................................................................   Passed   15.39 sec
          Start  251: rebase_verify_shard_2
   7/8107 Test  #200: performance_bisect ........................................................................................................   Passed   15.76 sec
          Start  190: conventions_function_bodies_shard_3
   8/8107 Test #7528: guest_file_vector .........................................................................................................   Passed   44.15 sec
          Start  250: rebase_verify_shard_1
   9/8107 Test  #251: rebase_verify_shard_2 .....................................................................................................   Passed   16.14 sec
7588/8107 Test #7356: guest_pthread_mutex_contention ............................................................................................***Timeout  60.09 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=0000000001039e70 self=0000000200000020
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=0000000001039ec8 self=00000002000001e0
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=0000000001039f20 self=00000002000003a0
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=0000000001039f78 self=0000000200000560
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=000000000103e7a0 self=0000000200000720
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=000000000103e7f8 self=00000002000008e0
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=000000000103e850 self=0000000200000aa0
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=000000000103e8a8 self=0000000200000c60
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e0 arg=000000000103e7a0 self=0000000200000e20
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff7b4eb17e
```
