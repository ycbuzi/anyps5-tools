# #28175 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46216579603
head b43fcf4631 merged into main d71093d47d as e94c0e5672; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1613s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7418; run 2: 99% tests passed, 4 tests failed out of 7418
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_file_vector
failed in one of the two runs only (not counted): guest_kernel_sys_ksem guest_semaphore_handoff

## failure output
```
6855/7418 Test #6854: guest_file_vector .........................................................................................................Exit code 0xc0000409***Exception:   3.73 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-2855304552100\concurrent.bin flags=0x2 nativeFlags=0x8002 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-2855304552100\large.bin flags=0x602 nativeFlags=0x8302 mode=0644
File vector check failed at line 213
FATAL: abort() (SIGABRT) on thread 6120
    #0 0x00007ff9ec5b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9ec5b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa0e26402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa0e8fbb04 ucrtbase.dll+0x7bb04
    [rsp+0x88] 0x00007ffa0fd4c040 KERNEL32.DLL+0x1c040
    [rsp+0xb8] 0x00007ffa0e8fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7c24e1919 guest_file_vector_tests.exe+0x1919
    [rsp+0x118] 0x00007ff7c24ef6dd guest_file_vector_tests.exe+0xf6dd
    [rsp+0x368] 0x00007ffa0c20eae8 apphelp.dll+0xeae8
    [rsp+0x1518] 0x00007ff7c24e176b guest_file_vector_tests.exe+0x176b
    [rsp+0x1528] 0x00007ff7c24e3248 guest_file_vector_tests.exe+0x3248
    [rsp+0x1558] 0x00007ff7c24e13ba guest_file_vector_tests.exe+0x13ba
    [rsp+0x15f8] 0x00007ff7c24e1080 guest_file_vector_tests.exe+0x1080
    [rsp+0x1638] 0x00007ffa0fd44f80 KERNEL32.DLL+0x14f80
    [rsp+0x1668] 0x00007ffa10d5edcb ntdll.dll+0x7edcb
  all threads:
  thread 2088 '': rip 0x00007ffa10d83ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014df698 rbp 0x0000000000000000
    stack return address candidates:
--
   5/7418 Test #6854: guest_file_vector .........................................................................................................Exit code 0xc0000409***Exception:   4.23 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-2954200002800\concurrent.bin flags=0x2 nativeFlags=0x8002 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-2954200002800\large.bin flags=0x602 nativeFlags=0x8302 mode=0644
File vector check failed at line 213
FATAL: abort() (SIGABRT) on thread 119492
    #0 0x00007ff9ec801f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9ec802125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa0e26402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa0e8fbb04 ucrtbase.dll+0x7bb04
    [rsp+0x88] 0x00007ffa0fd4c040 KERNEL32.DLL+0x1c040
1153/7418 Test #1140: guest_kernel_sys_ksem .....................................................................................................***Failed    6.23 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1155: test_thread_local_destructors
1154/7418 Test #1136: guest_rudp_poll ...........................................................................................................   Passed    7.49 sec
          Start 1156: test_thread_local_destructors_shard_1
1155/7418 Test #1153: host_thread_mxcsr .........................................................................................................   Passed    9.44 sec
          Start 1157: test_thread_local_destructors_shard_2
1156/7418 Test #1154: prx_thread_local_destructors ..............................................................................................   Passed   16.62 sec
          Start 1158: test_thread_local_destructors_shard_3
1157/7418 Test #1156: test_thread_local_destructors_shard_1 .....................................................................................   Passed   11.64 sec
          Start 1159: thread_local_destructors_unusable_nm
1158/7418 Test #1159: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1160: guest_np_cpp_web_api_catalog_leaderboards
1159/7418 Test #1160: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.09 sec
          Start 1161: guest_np_cpp_web_api_intrusive_ptr
1160/7418 Test #1161: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.10 sec
          Start 1162: guest_np_cpp_web_api_friends
1161/7418 Test #1157: test_thread_local_destructors_shard_2 .....................................................................................   Passed    7.57 sec
          Start 1163: guest_np_cpp_web_api_signed_out
1162/7418 Test #1155: test_thread_local_destructors .............................................................................................   Passed   12.92 se
```
