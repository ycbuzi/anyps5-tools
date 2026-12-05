# #29084 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47514225910
head 938ee26cae merged into main 6a4552660b as b74c389155; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1492s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7712; run 2: 99% tests passed, 3 tests failed out of 7712
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## failure output
```
6899/7712 Test #6917: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.73 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff71e2f18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5632
    #0 0x00007ff85fbd2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff85fbd2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff87f6f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff87f60bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff87f60cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff71e2f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff881f72550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff71e2f176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff71e2f1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff71e2f13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff71e2f1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff880864f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff881f9edcb ntdll.dll+0x7edcb
  all threads:
  thread 1360 '': rip 0x00007ff881fc3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016efb58 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff881f2b77f ntdll.dll+0xb77f
      0x00007ff880864f80 KERNEL32.DLL+0x14f80
      0x00007ff881f9edcb ntdll.dll+0x7edcb
  thread 3436 '': rip 0x00007ff881fc3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018ef668 rbp 0x0000000000000000
--
   5/7712 Test #6917: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.86 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff71e2f18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 131260
    #0 0x00007ff85fbd2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff85fbd2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff87f6f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff87f60bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff87f60cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff71e2f38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff881f72550 ntdll.dll+0x52550
1171/7712 Test #1157: guest_kernel_sys_ksem .....................................................................................................***Failed    6.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
check failed at line 193

          Start 1173: test_thread_local_destructors_shard_1
1172/7712 Test #1170: host_thread_mxcsr .........................................................................................................   Passed   11.03 sec
          Start 1174: test_thread_local_destructors_shard_2
1173/7712 Test #1173: test_thread_local_destructors_shard_1 .....................................................................................   Passed   16.11 sec
          Start 1175: test_thread_local_destructors_shard_3
1174/7712 Test #1171: prx_thread_local_destructors ..............................................................................................   Passed   20.57 sec
          Start 1176: thread_local_destructors_unusable_nm
1175/7712 Test #1176: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1177: guest_np_cpp_web_api_catalog_leaderboards
1176/7712 Test #1177: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.11 sec
          Start 1178: guest_np_cpp_web_api_intrusive_ptr
1177/7712 Test #1172: test_thread_local_destructors .............................................................................................   Passed   18.72 sec
          Start 1179: guest_np_cpp_web_api_friends
1178/7712 Test #1178: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.24 sec
          Start 1180: guest_np_cpp_web_api_signed_out
1179/7712 Test #1179: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.22 sec
          Start 1181: guest_np_cpp_web_api_offline
1180/7712 Test #1180: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.12 sec
          Start 1182: guest_np_cpp_web_api_matches
1181/7712 Test #1181: guest_np_cpp_web_api_offline .....................................
```
