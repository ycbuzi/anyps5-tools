# #24217 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46866128282
head 44f710109b merged into main fc294cbbb5 as bf43a24423; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 2180s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7499; run 2: 99% tests passed, 3 tests failed out of 7499
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: prx_thread_local_destructors
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
6693/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.50 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff632f018e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 800
    #0 0x00007ff9132a1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9132a2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff93828402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff93872bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff93872cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff632f038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff93aaf2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff632f0176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff632f01da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff632f013ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff632f01080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff938dd4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff93ab1edcb ntdll.dll+0x7edcb
  all threads:
  thread 4980 '': rip 0x00007ff93ab43ec4 ntdll.dll+0xa3ec4 rsp 0x000000000181f6b8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff93aaab77f ntdll.dll+0xb77f
      0x00007ff938dd4f80 KERNEL32.DLL+0x14f80
      0x00007ff93ab1edcb ntdll.dll+0x7edcb
  thread 2080 '': rip 0x00007ff93ab43ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001a1f6b8 rbp 0x0000000000000000
--
   3/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................   Passed    0.86 sec
          Start 4038: agc_shader_replay_requests
   4/7499 Test #3270: agc_driver_pm4_replay .....................................................................................................   Passed    0.41 sec
          Start 6935: guest_file_vector
   5/7499 Test #4038: agc_shader_replay_requests ................................................................................................   Passed    0.11 sec
          Start 4359: guest_ces_wide_module
   6/7499 Test #1142: guest_kernel_sys_ksem .....................................................................................................   Passed    5.61 sec
          Start 4358: guest_ces_wide
   7/7499 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed    7.27 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

1155/7499 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.13 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
check failed at line 192

          Start 1157: test_thread_local_destructors
1156/7499 Test #1138: guest_rudp_poll ...........................................................................................................   Passed    7.27 sec
          Start 1158: test_thread_local_destructors_shard_1
1157/7499 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    9.66 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7499 Test #1157: test_thread_local_destructors .............................................................................................   Passed   14.37 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7499 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   18.74 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libc.prx: __emutls_get_address_nid_postfix registers a thread_local destructor



          Start 1161: thread_local_destructors_unusable_nm
1160/7499 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7499 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.11 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
--
   6/7499 Test #1142: guest_kernel_sys_ksem .....................................................................................................   Passed    5.61 sec
          Start 4358: guest_ces_wide
   7/7499 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed    7.27 sec
CMake Error at D:/a/AnyPS5/An
```
