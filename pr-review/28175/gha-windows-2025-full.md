# #28175 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46216579603
head b43fcf4631 merged into main d71093d47d as 6c8ef83cb7; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2378s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7418; run 2: 99% tests passed, 1 tests failed out of 7418
failing on main too: none
new failures: guest_file_vector
failed in one of the two runs only (not counted): windows_write_watch

## failure output
```
6855/7418 Test #6854: guest_file_vector .........................................................................................................Exit code 0xc0000409***Exception:   3.39 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 533 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-3798170928400\concurrent.bin flags=0x2 nativeFlags=0x8002 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-3798170928400\large.bin flags=0x602 nativeFlags=0x8302 mode=0644
File vector check failed at line 213
FATAL: abort() (SIGABRT) on thread 136240
    #0 0x00007ff96d621f18 libc.prx+0x41f18
    #1 0x00007ff96d8105c1 libc.prx+0x2305c1
    #2 0x0000000000ffe550
  stack return address candidates:
    [rsp+0x8] 0x00007ff96d622125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff96d622110 libc.prx+0x42110
    [rsp+0x38] 0x00007ff991f519a9 ucrtbase.dll+0xc19a9
    [rsp+0x68] 0x00007ff9941b5e70 KERNEL32.DLL+0x35e70
    [rsp+0x88] 0x00007ff9941b5e70 KERNEL32.DLL+0x35e70
    [rsp+0xb8] 0x00007ff991f34ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff7fe3d1919 guest_file_vector_tests.exe+0x1919
    [rsp+0x118] 0x00007ff7fe3df6dd guest_file_vector_tests.exe+0xf6dd
    [rsp+0x258] 0x00007ff9922898dc KERNELBASE.dll+0x598dc
    [rsp+0x1518] 0x00007ff7fe3d176b guest_file_vector_tests.exe+0x176b
    [rsp+0x1528] 0x00007ff7fe3d3248 guest_file_vector_tests.exe+0x3248
    [rsp+0x1558] 0x00007ff7fe3d13ba guest_file_vector_tests.exe+0x13ba
    [rsp+0x15f8] 0x00007ff7fe3d1080 guest_file_vector_tests.exe+0x1080
    [rsp+0x1638] 0x00007ff9941add37 KERNEL32.DLL+0x2dd37
    [rsp+0x1668] 0x00007ff994cdf2bc ntdll.dll+0x3f2bc
--
   4/7418 Test #6854: guest_file_vector .........................................................................................................Exit code 0xc0000409***Exception:   3.80 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 535 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-3905876788300\concurrent.bin flags=0x2 nativeFlags=0x8002 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-3905876788300\large.bin flags=0x602 nativeFlags=0x8302 mode=0644
File vector check failed at line 213
FATAL: abort() (SIGABRT) on thread 120264
    #0 0x00007ff95a341f18 libc.prx+0x41f18
    #1 0x00007ff95a5305c1 libc.prx+0x2305c1
    #2 0x00000000009fe910
  stack return address candidates:
    [rsp+0x8] 0x00007ff95a342125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff95a342110 libc.prx+0x42110
1077/7418 Test #1076: windows_write_watch .......................................................................................................***Failed    0.29 sec
cannot restore full resident run protection

          Start 1079: guest_kernel_sys_login
1078/7418 Test #1079: guest_kernel_sys_login ....................................................................................................   Passed    0.04 sec
          Start 1080: undeliverable_host_exception
1079/7418 Test #1080: undeliverable_host_exception ..............................................................................................   Passed    0.38 sec
          Start 1081: guest_kernel_sys_uuid
1080/7418 Test #1081: guest_kernel_sys_uuid .....................................................................................................   Passed    0.03 sec
          Start 1082: guest_kernel_sys_lwfs
1081/7418 Test #1082: guest_kernel_sys_lwfs .....................................................................................................   Passed    0.04 sec
          Start 1083: guest_kernel_sys_thread_name
1082/7418 Test #1083: guest_kernel_sys_thread_name ..............................................................................................   Passed    0.04 sec
          Start 1084: crash_text
1083/7418 Test #1084: crash_text ................................................................................................................   Passed    0.01 sec
          Start 1085: guest_kernel_sys_pselect
1084/7418 Test #1038: nid_patcher_native_paths ..................................................................................................   Passed    5.84 sec
          Start 1086: windows_crash_thread_name
1085/7418 Test #1086: windows_crash_thread_name .................................................................................................   Passed    0.04 sec
          Start 1087: windows_crash_text
1086/7418 Test #1087: windows_crash_text ........................................................................................................   Passed    0.03 sec
          Start 1088: windows_integer_overflow_report
1087/7418 Test #1088: windows_integer_overflow_report ...........................................................................................   Passed    0.05 sec
          Start 1089: guest_kernel_sys_wait_wait3
1088/7418 Test #1078: windows_shared_map_cost ...................................................................................................   Passed    1.10 sec
          Start 1090: guest_kernel_sys_wait_wait3_patched
--
   2/7418 Test #1076: windows_write_watch ...............................................................................
```
