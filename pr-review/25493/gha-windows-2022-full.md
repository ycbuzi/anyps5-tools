# #25493 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head ee7a73bacf merged into main b3c7769bc5 as d9d72d12ef; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 2232s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7488; run 2: 99% tests passed, 3 tests failed out of 7488
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_np_manager
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## failure output
```
6683/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.61 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7db0518e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6096
    #0 0x00007ff8177f1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff8177f2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff83b89402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff83b51bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff83b51cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7db0538d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff83de32550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7db05176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7db051da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7db0513ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7db051080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff83c9f4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff83de5edcb ntdll.dll+0x7edcb
  all threads:
  thread 2688 '': rip 0x00007ff83de83ec4 ntdll.dll+0xa3ec4 rsp 0x000000000165f928 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff83ddeb77f ntdll.dll+0xb77f
      0x00007ff83c9f4f80 KERNEL32.DLL+0x14f80
      0x00007ff83de5edcb ntdll.dll+0x7edcb
  thread 1660 '': rip 0x00007ff83de83ec4 ntdll.dll+0xa3ec4 rsp 0x000000000185f4e8 rbp 0x0000000000000000
--
   6/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................   Passed    0.87 sec
          Start 4343: guest_ces_unicode
   7/7488 Test #1142: guest_kernel_sys_ksem .....................................................................................................   Passed    5.64 sec
          Start 4344: guest_ces_unicode_module
   8/7488 Test #4343: guest_ces_unicode .........................................................................................................   Passed   56.62 sec
          Start 2928: agc_driver_graphics
   9/7488 Test #4344: guest_ces_unicode_module ..................................................................................................   Passed   57.58 sec
          Start 2917: agc_graphics_profile_draw
  10/7488 Test #4347: guest_ces_wide ............................................................................................................   Passed   65.91 sec
          Start 6924: guest_file_vector
  11/7488 Test #4348: guest_ces_wide_module .....................................................................................................   Passed   66.03 sec
          Start 6754: guest_pthread_mutex_contention
  12/7488 Test #6924: guest_file_vector .........................................................................................................   Passed   31.93 sec
1155/7488 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.30 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1157: test_thread_local_destructors
1156/7488 Test #1138: guest_rudp_poll ...........................................................................................................   Passed    7.35 sec
          Start 1158: test_thread_local_destructors_shard_1
1157/7488 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    9.53 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7488 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   14.33 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7488 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed   10.16 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7488 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7488 Test #1157: test_thread_local_destructors .............................................................................................   Passed   15.61 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
1162/7488 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.12 sec
          Start 1164: guest_np_cpp_web_api_friends
1163/7488 Test #1164: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.12 sec
          Start 1165: guest_np_cpp_web_api_signed_out
1164/7488 Test #1163: guest_np_cpp_web_api_intrusive_ptr 
```
