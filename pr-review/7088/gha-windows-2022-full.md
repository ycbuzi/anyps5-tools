# #7088 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46622170918
head f4155ddf07 merged into main 483b81fb5a as df8ab088a8; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 727s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7496; run 2: 99% tests passed, 4 tests failed out of 7496
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_kqueue
failed in one of the two runs only (not counted): guest_time_conversion

## failure output
```
1155/7496 Test #1142: guest_kernel_sys_ksem .....................................................................................................***Failed    6.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1157: test_thread_local_destructors
1156/7496 Test #1138: guest_rudp_poll ...........................................................................................................   Passed    7.69 sec
          Start 1158: test_thread_local_destructors_shard_1
1157/7496 Test #1155: host_thread_mxcsr .........................................................................................................   Passed    9.90 sec
          Start 1159: test_thread_local_destructors_shard_2
1158/7496 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   14.28 sec
          Start 1160: test_thread_local_destructors_shard_3
1159/7496 Test #1159: test_thread_local_destructors_shard_2 .....................................................................................   Passed   10.21 sec
          Start 1161: thread_local_destructors_unusable_nm
1160/7496 Test #1161: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.05 sec
          Start 1162: guest_np_cpp_web_api_catalog_leaderboards
1161/7496 Test #1157: test_thread_local_destructors .............................................................................................   Passed   16.04 sec
          Start 1163: guest_np_cpp_web_api_intrusive_ptr
1162/7496 Test #1162: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.24 sec
          Start 1164: guest_np_cpp_web_api_friends
1163/7496 Test #1163: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.24 sec
          Start 1165: guest_np_cpp_web_api_signed_out
1164/7496 Test #1164: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.23 sec
          Start 1166: guest_np_cpp_web_api_offline
1165/7496 Test #1165: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.23 sec
          Start 1167: guest_np_cpp_web_api_matches
--
   5/7496 Test #1142: guest_kernel_sys_ksem .....................................................................................................   Passed    5.62 sec
          Start 4352: guest_ces_unicode_module
   6/7496 Test #6889: guest_kqueue ..............................................................................................................Exit code 0xc0000409***Exception:   8.23 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-kqueue-procdesc-file-123580-2310109640200 flags=0x202 nativeFlags=0x8102 mode=0644
[src/Open.cpp:484 sceKernelOpen] path=anyps5-kqueue-procdesc-directory-123580-2310111057400 flags=0x20000 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/random flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
kqueue check failed at core/libs/tests/GuestKqueue.cpp:1110
FATAL: abort() (SIGABRT) on thread 123524
6882/7496 Test #6889: guest_kqueue ..............................................................................................................Exit code 0xc0000409***Exception:   8.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-kqueue-procdesc-file-125324-2182412169800 flags=0x202 nativeFlags=0x8102 mode=0644
[src/Open.cpp:484 sceKernelOpen] path=anyps5-kqueue-procdesc-directory-125324-2182413596600 flags=0x20000 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/random flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:484 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
kqueue check failed at core/libs/tests/GuestKqueue.cpp:1110
FATAL: abort() (SIGABRT) on thread 125328
    #0 0x00007ff9da671f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9da672125 libc.prx+0x42125
    [rsp+0x18] 
```
