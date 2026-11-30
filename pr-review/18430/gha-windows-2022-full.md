# #18430 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46485389277
head 215cd2bca1 merged into main 76d0a4a7dc as eb316ae6b2; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1766s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7494; run 2: 99% tests passed, 3 tests failed out of 7494
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: jsc_content_search_utilities
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
6688/7494 Test #6708: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.42 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6f4d218e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2572
    #0 0x00007ffb9a551f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb9a552125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffbcc44402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbcc0ebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffbcc0ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6f4d238d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffbceb92550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6f4d2176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6f4d21da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6f4d213ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6f4d21080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffbcd024f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffbcebbedcb ntdll.dll+0x7edcb
  all threads:
  thread 6956 '': rip 0x00007ffbcebe3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000123f9a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffbceb4b77f ntdll.dll+0xb77f
      0x00007ffbcd024f80 KERNEL32.DLL+0x14f80
      0x00007ffbcebbedcb ntdll.dll+0x7edcb
  thread 4220 '': rip 0x00007ffbcebe3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000143f7d8 rbp 0x0000000000000000
--
   6/7494 Test #6708: guest_cpu_time_clocks .....................................................................................................   Passed    0.87 sec
          Start 4347: guest_ces_unicode
   7/7494 Test #1142: guest_kernel_sys_ksem .....................................................................................................   Passed    5.63 sec
          Start 4348: guest_ces_unicode_module
   8/7494 Test #4347: guest_ces_unicode .........................................................................................................   Passed   55.59 sec
          Start 2917: agc_graphics_profile_draw
   9/7494 Test #4348: guest_ces_unicode_module ..................................................................................................   Passed   56.79 sec
          Start 2928: agc_driver_graphics
  10/7494 Test #4352: guest_ces_wide_module .....................................................................................................   Passed   64.91 sec
          Start 6930: guest_file_vector
  11/7494 Test #4351: guest_ces_wide ............................................................................................................   Passed   65.05 sec
          Start 6760: guest_pthread_mutex_contention
  12/7494 Test #6760: guest_pthread_mutex_contention ............................................................................................   Passed   30.05 sec
1156/7494 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.26 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1158: test_thread_local_destructors_shard_1
1157/7494 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    9.87 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7494 Test #1157: test_thread_local_destructors .............................................................................................   Passed   15.56 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7494 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   16.36 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7494 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7494 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.12 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
1162/7494 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed   10.81 sec
          Start 1164: guest_np_cpp_web_api_friends
1163/7494 Test #1156: prx_thread_local_destructors ..............................................................................................   Passed   20.70 sec
          Start 1165: guest_np_cpp_web_api_signed_out
1164/7494 Test #1163: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.24 sec
          Start 1166: guest_np_cpp_web_api_offline
1165/7494 Test #1165: guest_np_cpp_web_api_signed_out ....
```
