# #24402 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47129453188
head b2188fa8af merged into main c1593e4e1d as 8334459c3b; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2521s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7534; run 2: 99% tests passed, 3 tests failed out of 7534
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_icu_display_keyword_value

## failure output
```
4767/7534 Test #4786: guest_icu_display_keyword_value ...........................................................................................Exit code 0xc0000409***Exception:   0.45 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) 6973P-C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
uloc_getDisplayKeywordValue check failed at line 106
FATAL: abort() (SIGABRT) on thread 3696
    #0 0x00007fff8c702398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007fff8c7025a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007fffb183402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffb1debb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffb1decad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff72a16181b guest_icu_display_keyword_value_tests.exe+0x181b
    [rsp+0x128] 0x00007ff72a1619b3 guest_icu_display_keyword_value_tests.exe+0x19b3
    [rsp+0x258] 0x00007ff72a161e49 guest_icu_display_keyword_value_tests.exe+0x1e49
    [rsp+0x278] 0x00007fffb405739a ntdll.dll+0x1739a
    [rsp+0x2a8] 0x00007fffb405b57d ntdll.dll+0x1b57d
    [rsp+0x3d8] 0x00007ff72a1cef1c guest_icu_display_keyword_value_tests.exe+0x6ef1c
    [rsp+0x4d8] 0x00007fffb4092550 ntdll.dll+0x52550
    [rsp+0x658] 0x00007ff72a16176b guest_icu_display_keyword_value_tests.exe+0x176b
    [rsp+0x668] 0x00007ff72a1c4248 guest_icu_display_keyword_value_tests.exe+0x64248
    [rsp+0x698] 0x00007ff72a1613ba guest_icu_display_keyword_value_tests.exe+0x13ba
    [rsp+0x738] 0x00007ff72a161080 guest_icu_display_keyword_value_tests.exe+0x1080
    [rsp+0x778] 0x00007fffb2e14f80 KERNEL32.DLL+0x14f80
    [rsp+0x7a8] 0x00007fffb40bedcb ntdll.dll+0x7edcb
  all threads:
  thread 5832 '': rip 0x00007fffb40e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000012af4d8 rbp 0x0000000000000000
--
   1/7534 Test #4786: guest_icu_display_keyword_value ...........................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) 6973P-C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
uloc_getDisplayKeywordValue check failed at line 106
FATAL: abort() (SIGABRT) on thread 134860
    #0 0x00007fff8fa52398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007fff8fa525a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007fffb183402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffb1debb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffb1decad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff72a16181b guest_icu_display_keyword_value_tests.exe+0x181b
    [rsp+0x128] 0x00007ff72a1619b3 guest_icu_display_keyword_value_tests.exe+0x19b3
1156/7534 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) 6973P-C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
check failed at line 192

          Start 1158: test_thread_local_destructors_shard_1
1157/7534 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    8.60 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7534 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed    7.14 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7534 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   12.17 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7534 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7534 Test #1156: prx_thread_local_destructors ..............................................................................................   Passed   16.13 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
1162/7534 Test #1157: test_thread_local_destructors .............................................................................................   Passed   13.61 sec
          Start 1164: guest_np_cpp_web_api_friends
1163/7534 Test #1163: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.07 sec
          Start 1165: guest_np_cpp_web_api_signed_out
1164/7534 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.14 sec
          Start 1166: guest_np_cpp_web_api_offline
1165/7534 Test #1164: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.13 sec
          Start 1167: guest_np_cpp_web_api_matches
1166/7534 Test #1165: guest_np_cpp_we
```
