# #22891 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46341618156
head 1b6e324ef3 merged into main 06b3505cf7 as 5b9b4e13fe; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 852s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7467; run 2: 99% tests passed, 3 tests failed out of 7467
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: nkwebkit_securityorigin
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## failure output
```
1154/7467 Test #1141: guest_kernel_sys_ksem .....................................................................................................***Failed    6.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1156: test_thread_local_destructors
1155/7467 Test #1137: guest_rudp_poll ...........................................................................................................   Passed    6.92 sec
          Start 1157: test_thread_local_destructors_shard_1
1156/7467 Test #1154: host_thread_mxcsr .........................................................................................................   Passed    9.05 sec
          Start 1158: test_thread_local_destructors_shard_2
1157/7467 Test #1157: test_thread_local_destructors_shard_1 .....................................................................................   Passed   11.25 sec
          Start 1159: test_thread_local_destructors_shard_3
1158/7467 Test #1155: prx_thread_local_destructors ..............................................................................................   Passed   16.22 sec
          Start 1160: thread_local_destructors_unusable_nm
1159/7467 Test #1160: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.03 sec
          Start 1161: guest_np_cpp_web_api_catalog_leaderboards
1160/7467 Test #1161: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.10 sec
          Start 1162: guest_np_cpp_web_api_intrusive_ptr
1161/7467 Test #1162: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.10 sec
          Start 1163: guest_np_cpp_web_api_friends
1162/7467 Test #1156: test_thread_local_destructors .............................................................................................   Passed   12.73 sec
          Start 1164: guest_np_cpp_web_api_signed_out
1163/7467 Test #1163: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.20 sec
          Start 1165: guest_np_cpp_web_api_offline
1164/7467 Test #1158: test_thread_local_destructors_shard_2 .....................................................................................   Passed    7.69 sec
          Start 1166: guest_np_cpp_web_api_matches
--
   6/7467 Test #1141: guest_kernel_sys_ksem .....................................................................................................   Passed    5.57 sec
          Start 4333: guest_ces_unicode
   7/7467 Test #4333: guest_ces_unicode .........................................................................................................   Passed   36.34 sec
          Start 4334: guest_ces_unicode_module
   8/7467 Test #4338: guest_ces_wide_module .....................................................................................................   Passed   41.68 sec
          Start 2923: agc_driver_graphics
   9/7467 Test #6903: guest_file_vector .........................................................................................................   Passed   42.15 sec
          Start 2912: agc_graphics_profile_draw
  10/7467 Test #4337: guest_ces_wide ............................................................................................................   Passed   42.34 sec
          Start 6733: guest_pthread_mutex_contention
  11/7467 Test #6733: guest_pthread_mutex_contention ............................................................................................   Passed   24.75 sec
          Start  190: performance_bisect
  12/7467 Test #2923: agc_driver_graphics .......................................................................................................   Passed   30.81 sec
5650/7467 Test #5666: nkwebkit_securityorigin ...................................................................................................Exit code 0xc0000374***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 5670: nkwebkit_securityoriginfromstring
5651/7467 Test #5668: nkwebkit_securityorigindataequality .......................................................................................   Passed    0.12 sec
          Start 5671: nkwebkit_securitypolicy
5652/7467 Test #5667: nkwebkit_securityoriginaccess .............................................................................................   Passed    0.21 sec
          Start 5672: nkwebkit_serializedcryptokeywrap
5653/7467 Test #5669: nkwebkit_securityorigindatabaseidentifier .................................................................................   Passed    0.19 sec
          Start 5673: nkwebkit_sessioncookieisolation
5654/7467 Test #5671: nkwebkit_securitypolicy ...................................................................................................   Passed    0.12 sec
          Start 5674: nkwebkit_sessioncookies
5655/7467 Test #5670: nkwebkit_securityoriginfromstring ...
```
