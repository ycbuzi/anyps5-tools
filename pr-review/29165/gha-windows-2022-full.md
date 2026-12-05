# #29165 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47546088820
head 581eaf447a merged into main 048bd28f30 as 9c2ffb34e5; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1798s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7905; run 2: 99% tests passed, 4 tests failed out of 7905
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_freetype_outline_bitmap
failed in one of the two runs only (not counted): guest_kernel_sys_ksem guest_sandbox_certificate_race

## failure output
```
4817/7905 Test #4835: guest_freetype_outline_bitmap .............................................................................................Exit code 0xc0000409***Exception:   0.20 sec
FreeType outline bitmap check failed at line 140
FATAL: abort() (SIGABRT) on thread 7528
    #0 0x00007ffad7132be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffad7132e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffaf7c2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffaf7b0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffaf7b0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6032d1829 guest_freetype_outline_bitmap_tests.exe+0x1829
    [rsp+0x118] 0x00007ff603378bf3 guest_freetype_outline_bitmap_tests.exe+0xa8bf3
    [rsp+0x168] 0x00007ffafa5fe2d9 ntdll.dll+0x9e2d9
    [rsp+0x1d0] 0x00007ffaf7aa8670 ucrtbase.dll+0x18670
    [rsp+0x228] 0x00007ffafa57716b ntdll.dll+0x1716b
    [rsp+0x298] 0x00007ffafa594b8c ntdll.dll+0x34b8c
    [rsp+0x328] 0x00007ffafa57ea93 ntdll.dll+0x1ea93
    [rsp+0x3d8] 0x00007ffafa589fe1 ntdll.dll+0x29fe1
    [rsp+0x408] 0x00007ffafa589ac3 ntdll.dll+0x29ac3
    [rsp+0x478] 0x00007ffafa594acd ntdll.dll+0x34acd
    [rsp+0x538] 0x00007ffafa57ca7f ntdll.dll+0x1ca7f
    [rsp+0x708] 0x00007ffafa57a8c1 ntdll.dll+0x1a8c1
    [rsp+0x738] 0x00007ffafa5b2550 ntdll.dll+0x52550
    [rsp+0x838] 0x00007ff6032d176b guest_freetype_outline_bitmap_tests.exe+0x176b
    [rsp+0x848] 0x00007ff60336f8c8 guest_freetype_outline_bitmap_tests.exe+0x9f8c8
    [rsp+0x878] 0x00007ff6032d13ba guest_freetype_outline_bitmap_tests.exe+0x13ba
    [rsp+0x918] 0x00007ff6032d1080 guest_freetype_outline_bitmap_tests.exe+0x1080
--
   1/7905 Test #4835: guest_freetype_outline_bitmap .............................................................................................Exit code 0xc0000409***Exception:   0.12 sec
FreeType outline bitmap check failed at line 140
FATAL: abort() (SIGABRT) on thread 11492
    #0 0x00007ffad7132be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffad7132e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffaf7c2402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffaf7b0bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffaf7b0cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6032d1829 guest_freetype_outline_bitmap_tests.exe+0x1829
    [rsp+0x118] 0x00007ff603378bf3 guest_freetype_outline_bitmap_tests.exe+0xa8bf3
    [rsp+0x168] 0x00007ffafa5fe2d9 ntdll.dll+0x9e2d9
    [rsp+0x1d0] 0x00007ffaf7aa8670 ucrtbase.dll+0x18670
1364/7905 Test #1350: guest_kernel_sys_ksem .....................................................................................................***Failed    6.07 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 193

          Start 1366: test_thread_local_destructors_shard_1
1365/7905 Test #1363: host_thread_mxcsr .........................................................................................................   Passed    8.76 sec
          Start 1367: test_thread_local_destructors_shard_2
1366/7905 Test #1367: test_thread_local_destructors_shard_2 .....................................................................................   Passed    5.75 sec
          Start 1368: test_thread_local_destructors_shard_3
1367/7905 Test #1366: test_thread_local_destructors_shard_1 .....................................................................................   Passed   10.82 sec
          Start 1369: thread_local_destructors_unusable_nm
1368/7905 Test #1365: test_thread_local_destructors .............................................................................................   Passed   11.51 sec
          Start 1370: guest_np_cpp_web_api_catalog_leaderboards
1369/7905 Test #1364: prx_thread_local_destructors ..............................................................................................   Passed   14.62 sec
          Start 1371: guest_np_cpp_web_api_intrusive_ptr
1370/7905 Test #1369: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.03 sec
          Start 1372: guest_np_cpp_web_api_friends
1371/7905 Test #1370: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.06 sec
          Start 1373: guest_np_cpp_web_api_signed_out
1372/7905 Test #1371: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.06 sec
          Start 1374: guest_np_cpp_web_api_offline
1373/7905 Test #1373: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.06 sec
          Start 1375: guest_np_cpp_web_api_matches
1374/7905 Test #1372: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.11 sec
          Start 1376: savedata_native_write_replacement
--
   6/7905 Test #1350: guest_kernel_sys_ksem .....................................................................................................   Passed    5.53 sec
          Start 3212: agc_driver_graphics
   7/7905 Test #3201: agc_graphics_profile_draw .................................................................................................   Passed   22.85 sec
          Start 4648: guest_avplayer
   8/7905 Test #7162: guest_pthread_mutex_contention ...........................................................................................
```
