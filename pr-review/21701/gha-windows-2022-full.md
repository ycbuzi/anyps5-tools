# #21701 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47389518847
head b7e3d0d670 merged into main 82a605ad2c as 7359b29319; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1183s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7633; run 2: 99% tests passed, 3 tests failed out of 7633
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## failure output
```
6821/7633 Test #6841: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.41 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7678918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6984
    #0 0x00007ffce7ed2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce7ed2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0bce402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0b87bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0b87cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7678938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd0e192550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff76789176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff767891da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7678913ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff767891080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffd0c734f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffd0e1bedcb ntdll.dll+0x7edcb
  all threads:
  thread 7140 '': rip 0x00007ffd0e1e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000011ef568 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd0e14b77f ntdll.dll+0xb77f
      0x00007ffd0c734f80 KERNEL32.DLL+0x14f80
      0x00007ffd0e1bedcb ntdll.dll+0x7edcb
  thread 5240 '': rip 0x00007ffd0e1e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000013ef5e8 rbp 0x0000000000000000
--
   5/7633 Test #6841: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.87 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7678918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 121440
    #0 0x00007ffce7ed2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ffce7ed2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffd0bce402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd0b87bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd0b87cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7678938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffd0e192550 ntdll.dll+0x52550
1163/7633 Test #1150: guest_kernel_sys_ksem .....................................................................................................***Failed    6.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 193

          Start 1165: test_thread_local_destructors
1164/7633 Test #1146: guest_rudp_poll ...........................................................................................................   Passed    6.77 sec
          Start 1166: test_thread_local_destructors_shard_1
1165/7633 Test #1163: host_thread_mxcsr .........................................................................................................   Passed   10.22 sec
          Start 1167: test_thread_local_destructors_shard_2
1166/7633 Test #1167: test_thread_local_destructors_shard_2 .....................................................................................   Passed    9.80 sec
          Start 1168: test_thread_local_destructors_shard_3
1167/7633 Test #1166: test_thread_local_destructors_shard_1 .....................................................................................   Passed   16.58 sec
          Start 1169: thread_local_destructors_unusable_nm
1168/7633 Test #1169: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1170: guest_np_cpp_web_api_catalog_leaderboards
1169/7633 Test #1170: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.12 sec
          Start 1171: guest_np_cpp_web_api_intrusive_ptr
1170/7633 Test #1165: test_thread_local_destructors .............................................................................................   Passed   17.09 sec
          Start 1172: guest_np_cpp_web_api_friends
1171/7633 Test #1171: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.13 sec
          Start 1173: guest_np_cpp_web_api_signed_out
1172/7633 Test #1172: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.12 sec
          Start 1174: guest_np_cpp_web_api_offline
1173/7633 Test #1173: guest_np_cpp_web_api_signed_out ...............
```
