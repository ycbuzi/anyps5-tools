# #25470 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head 333da9d092 merged into main b3c7769bc5 as 461c9bf210; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1569s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7488; run 2: 99% tests passed, 3 tests failed out of 7488
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_np_manager
failed in one of the two runs only (not counted): guest_kernel_sys_ksem windows_write_watch

## failure output
```
1156/7488 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1158: test_thread_local_destructors_shard_1
1157/7488 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    9.07 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7488 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   12.07 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7488 Test #1156: prx_thread_local_destructors ..............................................................................................   Passed   16.24 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7488 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed    7.23 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7488 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
1162/7488 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.10 sec
          Start 1164: guest_np_cpp_web_api_friends
1163/7488 Test #1157: test_thread_local_destructors .............................................................................................   Passed   12.99 sec
          Start 1165: guest_np_cpp_web_api_signed_out
1164/7488 Test #1164: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.09 sec
          Start 1166: guest_np_cpp_web_api_offline
1165/7488 Test #1163: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.19 sec
          Start 1167: guest_np_cpp_web_api_matches
1166/7488 Test #1165: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.10 sec
          Start 1168: savedata_native_write_replacement
--
   7/7488 Test #1142: guest_kernel_sys_ksem .....................................................................................................   Passed    5.59 sec
          Start 4344: guest_ces_unicode_module
   8/7488 Test #4347: guest_ces_wide ............................................................................................................   Passed   40.45 sec
          Start 4343: guest_ces_unicode
   9/7488 Test #4344: guest_ces_unicode_module ..................................................................................................   Passed   36.64 sec
          Start 2917: agc_graphics_profile_draw
  10/7488 Test #6924: guest_file_vector .........................................................................................................   Passed   42.44 sec
          Start 2928: agc_driver_graphics
  11/7488 Test #4348: guest_ces_wide_module .....................................................................................................   Passed   42.81 sec
          Start 6754: guest_pthread_mutex_contention
  12/7488 Test #6754: guest_pthread_mutex_contention ............................................................................................   Passed   24.21 sec
          Start  239: rebase_verify
  13/7488 Test #2917: agc_graphics_profile_draw .................................................................................................   Passed   30.69 sec
5972/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 3580
    #0 0x00007ffabaaa1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffabaaa2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffadbcc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffadc39bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffadc39cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff68d811a9a guest_np_manager_tests.exe+0x1a9a
    [rsp+0x118] 0x00007ff68d8165b1 guest_np_manager_tests.exe+0x65b1
    [rsp+0x688] 0x00007ffade754fe5 ntdll.dll+0x14fe5
    [rsp+0x6c8] 0x00007ffade757a6a ntdll.dll+0x17a6a
    [rsp+0x7b8] 0x00007ffade75a8c1 ntdll.dll+0x1a8c1
    [rsp+0x7e8] 0x00007ffade75c94d ntdll.dll+0x1c94d
    [rsp+0x7f8] 0x00007ffadc33208b ucrtbase.dll+0x1208b
    [rsp+0x828] 0x00007ffade75b57d ntdll.dll+0x1b57d
    [rsp+0x868] 0x00007ffad5fe8d5f libwinpthread-1.dll+0x8d5f
    [rsp+0x878] 0x00007ffabab93fda libc.prx+0x133fda
    [rsp+0x898] 
```
