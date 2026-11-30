# #25703 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46461643027
head 1cc583a13b merged into main 9a1d772cf1 as 1ace9059ba; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1062s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7492; run 2: 99% tests passed, 3 tests failed out of 7492
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: prx_thread_local_destructors
failed in one of the two runs only (not counted): guest_cpu_time_clocks guest_kernel_sys_ksem

## failure output
```
6687/7492 Test #6706: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.72 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff65afe18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6188
    #0 0x00007fff01461f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fff01462125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff2376402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff23b3bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff23b3cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff65afe38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff25eb2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff65afe176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff65afe1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff65afe13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff65afe1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff24d54f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff25ededcb ntdll.dll+0x7edcb
  all threads:
  thread 4796 '': rip 0x00007fff25f03ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c5f8d8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff25e6b77f ntdll.dll+0xb77f
      0x00007fff24d54f80 KERNEL32.DLL+0x14f80
      0x00007fff25ededcb ntdll.dll+0x7edcb
  thread 6120 '': rip 0x00007fff25f03ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e5f508 rbp 0x0000000000000000
--
   3/7492 Test #6706: guest_cpu_time_clocks .....................................................................................................   Passed    0.81 sec
          Start 4031: agc_shader_replay_requests
   4/7492 Test #4031: agc_shader_replay_requests ................................................................................................   Passed    0.09 sec
          Start 6928: guest_file_vector
   5/7492 Test #3263: agc_driver_pm4_replay .....................................................................................................   Passed    0.49 sec
          Start 4352: guest_ces_wide_module
   6/7492 Test #1142: guest_kernel_sys_ksem .....................................................................................................   Passed    5.60 sec
          Start 4351: guest_ces_wide
   7/7492 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed    9.77 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

1155/7492 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.27 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
check failed at line 192

          Start 1157: test_thread_local_destructors
1156/7492 Test #1138: guest_rudp_poll ...........................................................................................................   Passed    7.55 sec
          Start 1158: test_thread_local_destructors_shard_1
1157/7492 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    9.58 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7492 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   13.51 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7492 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed    9.47 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7492 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7492 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.11 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
1162/7492 Test #1157: test_thread_local_destructors .............................................................................................   Passed   15.11 sec
          Start 1164: guest_np_cpp_web_api_friends
1163/7492 Test #1163: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.11 sec
          Start 1165: guest_np_cpp_web_api_signed_out
1164/7492 Test #1164: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.12 sec
          Start 1166: guest_np_cpp_web_api_offline
1165/7492 Test #1165: guest_np_cpp_web_api_signed_out ....
```
