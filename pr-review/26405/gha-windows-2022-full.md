# #26405 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46317293605
head a9f87aed6b merged into main 1f27e2abfa as 5028180bf2; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 447s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7462; run 2: 99% tests passed, 3 tests failed out of 7462
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_jxr_wmp
failed in one of the two runs only (not counted): guest_kernel_sys_ksem windows_write_watch

## failure output
```
5040/7462 Test #5058: guest_jxr_wmp .............................................................................................................Exit code 0xc0000409***Exception:   0.29 sec
[libc] unhandled exception 'St16invalid_argument' thrown from 00007ffde1376109
terminate called after throwing an instance of 'std::invalid_argument'
  what():  JXR WMP stream has no Write callback
FATAL: abort() (SIGABRT) on thread 8916
    #0 0x00007ffddaa71f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffddaa72125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffdfa7c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffdfac0bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffdfcf5a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ffde1376109 libSceJxr.prx+0x76109
    [rsp+0xb8] 0x00007ffdfac0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ffde1376109 libSceJxr.prx+0x76109
    [rsp+0xe8] 0x00007ffddab6a042 libc.prx+0x13a042
    [rsp+0x138] 0x00007ffddab6a000 libc.prx+0x13a000
    [rsp+0x148] 0x00007ffddab63dec libc.prx+0x133dec
    [rsp+0x150] 0x00007ffde1376109 libSceJxr.prx+0x76109
    [rsp+0x168] 0x00007ffde1376109 libSceJxr.prx+0x76109
    [rsp+0x178] 0x00007ffddab75103 libc.prx+0x145103
    [rsp+0x190] 0x00007ffde1376109 libSceJxr.prx+0x76109
    [rsp+0x1a0] 0x00007ffde1309760 libSceJxr.prx+0x9760
    [rsp+0x278] 0x00007ffddab7668e libc.prx+0x14668e
    [rsp+0x2a8] 0x00007ffde1376109 libSceJxr.prx+0x76109
    [rsp+0x2c0] 0x00007ffdfaba8670 ucrtbase.dll+0x18670
    [rsp+0x358] 0x00007ffde131519c libSceJxr.prx+0x1519c
--
   1/7462 Test #5058: guest_jxr_wmp .............................................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[libc] unhandled exception 'St16invalid_argument' thrown from 00007ffddf126109
terminate called after throwing an instance of 'std::invalid_argument'
  what():  JXR WMP stream has no Write callback
FATAL: abort() (SIGABRT) on thread 133580
    #0 0x00007ffddbb11f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffddbb12125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffdfa7c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffdfac0bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffdfcf5a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ffddf126109 libSceJxr.prx+0x76109
    [rsp+0xb8] 0x00007ffdfac0cad1 ucrtbase.dll+0x7cad1
1155/7462 Test #1141: guest_kernel_sys_ksem .....................................................................................................***Failed    6.17 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1157: test_thread_local_destructors_shard_1
1156/7462 Test #1154: host_thread_mxcsr .........................................................................................................   Passed    8.71 sec
          Start 1158: test_thread_local_destructors_shard_2
1157/7462 Test #1156: test_thread_local_destructors .............................................................................................   Passed   11.47 sec
          Start 1159: test_thread_local_destructors_shard_3
1158/7462 Test #1155: prx_thread_local_destructors ..............................................................................................   Passed   16.09 sec
          Start 1160: thread_local_destructors_unusable_nm
1159/7462 Test #1160: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1161: guest_np_cpp_web_api_catalog_leaderboards
1160/7462 Test #1161: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.10 sec
          Start 1162: guest_np_cpp_web_api_intrusive_ptr
1161/7462 Test #1162: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.10 sec
          Start 1163: guest_np_cpp_web_api_friends
1162/7462 Test #1163: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.19 sec
          Start 1164: guest_np_cpp_web_api_signed_out
1163/7462 Test #1158: test_thread_local_destructors_shard_2 .....................................................................................   Passed    7.85 sec
          Start 1165: guest_np_cpp_web_api_offline
1164/7462 Test #1157: test_thread_local_destructors_shard_1 .....................................................................................   Passed   12.65 sec
          Start 1166: guest_np_cpp_web_api_matches
1165/7462 Test #1164: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.10 sec
          Start 1167: savedata_native_write_replacement
--
   7/7462 Test #1141: guest_kernel_sys_ksem .....................................................................................................   Passed    5.59 sec
          Start 4331: guest_ces_unicode
   8/7462 Test #4336: guest_ces_wide_module .....................................................................................................   Passed   40.55 sec
          Start 4332: guest_ces_unicode_module
   9/7462 Test #4335: guest_ces_wide ............................................................................................................   Passed   41.05 sec
          Start 2910: agc_graphics_profile_draw
  10/7462 Test #6898: guest_file_vector .
```
