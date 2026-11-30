# #25099 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46317293605
head 2ed1fbb49e merged into main 1f27e2abfa as a298988ede; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 458s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7462; run 2: 99% tests passed, 4 tests failed out of 7462
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: prx_thread_local_destructors
failed in one of the two runs only (not counted): guest_kernel_sys_ksem nkwebkit_asyncfilestream

## failure output
```
1154/7462 Test #1141: guest_kernel_sys_ksem .....................................................................................................***Failed    6.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1156: test_thread_local_destructors
1155/7462 Test #1137: guest_rudp_poll ...........................................................................................................   Passed    7.31 sec
          Start 1157: test_thread_local_destructors_shard_1
1156/7462 Test #1154: host_thread_mxcsr .........................................................................................................   Passed   10.86 sec
          Start 1158: test_thread_local_destructors_shard_2
1157/7462 Test #1156: test_thread_local_destructors .............................................................................................   Passed   13.72 sec
          Start 1159: test_thread_local_destructors_shard_3
1158/7462 Test #1155: prx_thread_local_destructors ..............................................................................................***Failed   18.23 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libc.prx: __cxa_guard_acquire_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_release_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_abort_nid_postfix registers a thread_local destructor
    libc.prx: _ZTHN9LibcGuard5stackE registers a thread_local destructor



          Start 1160: thread_local_destructors_unusable_nm
1159/7462 Test #1160: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
--
   5/7462 Test #1141: guest_kernel_sys_ksem .....................................................................................................   Passed    5.60 sec
          Start 4336: guest_ces_wide_module
   6/7462 Test #1155: prx_thread_local_destructors ..............................................................................................***Failed    6.02 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libc.prx: __cxa_guard_acquire_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_release_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_abort_nid_postfix registers a thread_local destructor
    libc.prx: _ZTHN9LibcGuard5stackE registers a thread_local destructor


5421/7462 Test #5439: nkwebkit_asyncfilestream ..................................................................................................   Passed    0.20 sec
          Start 5441: nkwebkit_base
5422/7462 Test #5440: nkwebkit_authenticationchallenge ..........................................................................................   Passed    0.11 sec
          Start 5442: nkwebkit_basicfilteroperations
5423/7462 Test #5442: nkwebkit_basicfilteroperations ............................................................................................   Passed    0.11 sec
          Start 5443: nkwebkit_bidicontext
5424/7462 Test #5426: guest_msg_dialog_native ...................................................................................................   Passed    1.16 sec
          Start 5444: nkwebkit_blobdatafilereference
5425/7462 Test #5441: nkwebkit_base .............................................................................................................   Passed    0.23 sec
          Start 5445: nkwebkit_blobdataitem
5426/7462 Test #5443: nkwebkit_bidicontext ......................................................................................................   Passed    0.11 sec
          Start 5446: nkwebkit_bmallocfreelist
5427/7462 Test #5444: nkwebkit_blobdatafilereference ............................................................................................   Passed    0.12 sec
          Start 5447: nkwebkit_bmallocisoheap
5428/7462 Test #5445: nkwebkit_blobdataitem .....................................................................................................   Passed    0.12 sec
          Start 5448: nkwebkit_bmalloclargezeroed
5429/7462 Test #5446: nkwebkit_bmallocfreelist ..................................................................................................   Passed    0.19 sec
          Start 5449: nkwebkit_bundleframeattributes
5430/7462 Test #5447: nkwebkit_bmallocisoheap ...................................................................................................   Passed    0.12 sec
          Start 5450: nkwebkit_bundleframecontent
5431/7462 Test #5448: nkwebkit_bmalloclargezeroed ...............................................................................................   Passed    0.19 sec
          Start 5451: nkwebkit_bundleinspector
5432/7462 Test #5450: nkwebkit_bundleframecontent ...............................................................................................   Passed    0.18 sec
          Start 5452: nkwebkit_bundlememory
5433/7462 Test #5449: nkwebkit_bundleframeattributes ............................................................................................   Passed    0.20 sec
          Start 5453
```
