# #22690 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46239924030
head 0aaaa698c4 merged into main 1f56d72520 as 139ded647e; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1200s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7443; run 2: 99% tests passed, 3 tests failed out of 7443
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: windows_write_watch
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## failure output
```
1154/7443 Test #1141: guest_kernel_sys_ksem .....................................................................................................***Failed    6.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1156: test_thread_local_destructors
1155/7443 Test #1137: guest_rudp_poll ...........................................................................................................   Passed    8.41 sec
          Start 1157: test_thread_local_destructors_shard_1
1156/7443 Test #1154: host_thread_mxcsr .........................................................................................................   Passed    8.90 sec
          Start 1158: test_thread_local_destructors_shard_2
1157/7443 Test #1158: test_thread_local_destructors_shard_2 .....................................................................................   Passed    6.82 sec
          Start 1159: test_thread_local_destructors_shard_3
1158/7443 Test #1157: test_thread_local_destructors_shard_1 .....................................................................................   Passed   10.17 sec
          Start 1160: thread_local_destructors_unusable_nm
1159/7443 Test #1160: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.03 sec
          Start 1161: guest_np_cpp_web_api_catalog_leaderboards
1160/7443 Test #1155: prx_thread_local_destructors ..............................................................................................   Passed   16.23 sec
          Start 1162: guest_np_cpp_web_api_intrusive_ptr
1161/7443 Test #1161: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.18 sec
          Start 1163: guest_np_cpp_web_api_friends
1162/7443 Test #1162: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.19 sec
          Start 1164: guest_np_cpp_web_api_signed_out
1163/7443 Test #1163: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.09 sec
          Start 1165: guest_np_cpp_web_api_offline
1164/7443 Test #1156: test_thread_local_destructors .............................................................................................   Passed   12.48 sec
          Start 1166: guest_np_cpp_web_api_matches
--
   6/7443 Test #1141: guest_kernel_sys_ksem .....................................................................................................   Passed    5.58 sec
          Start 4313: guest_ces_unicode_module
   7/7443 Test #4313: guest_ces_unicode_module ..................................................................................................   Passed   36.04 sec
          Start 4312: guest_ces_unicode
   8/7443 Test #4317: guest_ces_wide_module .....................................................................................................   Passed   41.27 sec
          Start 2905: agc_graphics_profile_draw
   9/7443 Test #4316: guest_ces_wide ............................................................................................................   Passed   41.53 sec
          Start 2916: agc_driver_graphics
  10/7443 Test #6879: guest_file_vector .........................................................................................................   Passed   42.37 sec
          Start 6709: guest_pthread_mutex_contention
  11/7443 Test #6709: guest_pthread_mutex_contention ............................................................................................   Passed   25.14 sec
          Start  190: performance_bisect
  12/7443 Test #2905: agc_graphics_profile_draw .................................................................................................   Passed   30.67 sec
6308/7443 Test #6326: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 4712
    #0 0x00007ff976e61f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff976e62125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff998eb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff998c6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff998c6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff66051182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff66051de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ff99b45bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ff99b492500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff66051176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff660512258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6605113ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff660511080 video_out_h
```
