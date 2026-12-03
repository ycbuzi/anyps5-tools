# #27446 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46967579440
head 7013beab20 merged into main 4131f5185a as 81377e3f92; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 621s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7498; run 2: 99% tests passed, 3 tests failed out of 7498
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
6691/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff62a9718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6672
    #0 0x00007ffe7fdd1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe7fdd2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffea5fe402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffea5efbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffea5efcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff62a9738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffea8792550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff62a97176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff62a971da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff62a9713ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff62a971080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffea7a94f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffea87bedcb ntdll.dll+0x7edcb
  all threads:
  thread 3832 '': rip 0x00007ffea87e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018cf4a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffea874b77f ntdll.dll+0xb77f
      0x00007ffea7a94f80 KERNEL32.DLL+0x14f80
      0x00007ffea87bedcb ntdll.dll+0x7edcb
  thread 2696 '': rip 0x00007ffea87e3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001acf9d8 rbp 0x0000000000000000
--
   5/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.86 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff62a9718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122300
    #0 0x00007ffe7fdd1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe7fdd2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffea5fe402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffea5efbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffea5efcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff62a9738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffea8792550 ntdll.dll+0x52550
1155/7498 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1157: test_thread_local_destructors
1156/7498 Test #1138: guest_rudp_poll ...........................................................................................................   Passed    8.41 sec
          Start 1158: test_thread_local_destructors_shard_1
1157/7498 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    8.94 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7498 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed    9.90 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7498 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   13.27 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7498 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7498 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.12 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
1162/7498 Test #1163: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.12 sec
          Start 1164: guest_np_cpp_web_api_friends
1163/7498 Test #1157: test_thread_local_destructors .............................................................................................   Passed   15.60 sec
          Start 1165: guest_np_cpp_web_api_signed_out
1164/7498 Test #1164: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.23 sec
          Start 1166: guest_np_cpp_web_api_offline
1165/7498 Test #1165: guest_np_cpp_web_api_signed_out ...............
```
