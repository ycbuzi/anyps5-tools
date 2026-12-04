# #28846 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47267740415
head 125af9c269 merged into main 3f0f2f3f28 as 55aad9a82a; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 1 in 1026s, failed targets 1; run 1: 99% tests passed, 5 tests failed out of 7585; run 2: 99% tests passed, 3 tests failed out of 7585
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_libressl3_pem_keys
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## build errors
```
FAILED: [code=1] core/libs/prx/libSceLibreSsl3/CMakeFiles/guest_libressl3_pem_keys_tests.dir/tests/PemKeys.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DMBEDTLS_USER_CONFIG_FILE=\"D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSsl/MbedConfig.hpp\" -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/mbedtls/include -ID:/a/AnyPS5/AnyPS5/3rdparty/mbedtls/3rdparty/p256-m -ID:/a/AnyPS5/AnyPS5/3rdparty/mbedtls/3rdparty/p256-m/p256-m -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceLibreSsl3/CMakeFiles/guest_libressl3_pem_keys_tests.dir/tests/PemKeys.cpp.obj -MF core\libs\prx\libSceLibreSsl3\CMakeFiles\guest_libressl3_pem_keys_tests.dir\tests\PemKeys.cpp.obj.d -o core/libs/prx/libSceLibreSsl3/CMakeFiles/guest_libressl3_pem_keys_tests.dir/tests/PemKeys.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceLibreSsl3/tests/PemKeys.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceLibreSsl3/tests/PemKeys.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceLibreSsl3/tests/PemKeys.cpp:1774:41: error: overloaded function with no contextual type information
 1774 |         reinterpret_cast<void*>(HeapFree),
      |                                         ^
[7840/13032] Building CXX object core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_resourcerequest_tests.dir/tests/ResourceRequest.cpp.obj
[7841/13032] Building CXX object core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_regionguestpointers_tests.dir/tests/RegionGuestPointers.cpp.obj
[7842/13032] Building CXX object core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_resourcerequestauthorization_tests.dir/tests/ResourceRequestAuthorization.cpp.obj
```

## failure output
```
6777/7585 Test #6798: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.32 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff618db18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7720
    #0 0x00007fff0b642ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fff0b642dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007fff3053402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff303ebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff303ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff618db38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff32e92550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff618db176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff618db1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff618db13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff618db1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff31fb4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff32ebedcb ntdll.dll+0x7edcb
  all threads:
  thread 3808 '': rip 0x00007fff32ee3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018af668 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff32e4b77f ntdll.dll+0xb77f
      0x00007fff31fb4f80 KERNEL32.DLL+0x14f80
      0x00007fff32ebedcb ntdll.dll+0x7edcb
  thread 3480 '': rip 0x00007fff32ee3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001aaf6d8 rbp 0x0000000000000000
--
   6/7585 Test #6798: guest_cpu_time_clocks .....................................................................................................   Passed    0.88 sec
          Start 4414: guest_ces_unicode_module
   7/7585 Test #1143: guest_kernel_sys_ksem .....................................................................................................   Passed    5.65 sec
          Start 4413: guest_ces_unicode
   8/7585 Test #4414: guest_ces_unicode_module ..................................................................................................   Passed   56.48 sec
          Start 2960: agc_driver_graphics
   9/7585 Test #4413: guest_ces_unicode .........................................................................................................   Passed   57.30 sec
          Start 2949: agc_graphics_profile_draw
  10/7585 Test #4417: guest_ces_wide ............................................................................................................   Passed   65.28 sec
          Start 7020: guest_file_vector
  11/7585 Test #4418: guest_ces_wide_module .....................................................................................................   Passed   66.74 sec
          Start 6850: guest_pthread_mutex_contention
  12/7585 Test #7020: guest_file_vector .........................................................................................................   Passed   32.08 sec
1157/7585 Test #1143: guest_kernel_sys_ksem .....................................................................................................***Failed    6.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
check failed at line 192

          Start 1159: test_thread_local_destructors_shard_1
1158/7585 Test #1156: host_thread_mxcsr .........................................................................................................   Passed    9.73 sec
          Start 1160: test_thread_local_destructors_shard_2
1159/7585 Test #1159: test_thread_local_destructors_shard_1 .....................................................................................   Passed   15.84 sec
          Start 1161: test_thread_local_destructors_shard_3
1160/7585 Test #1158: test_thread_local_destructors .............................................................................................   Passed   16.49 sec
          Start 1162: thread_local_destructors_unusable_nm
1161/7585 Test #1162: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1163: guest_np_cpp_web_api_catalog_leaderboards
1162/7585 Test #1160: test_thread_local_destructors_shard_2 .....................................................................................   Passed   10.47 sec
          Start 1164: guest_np_cpp_web_api_intrusive_ptr
1163/7585 Test #1163: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.12 sec
          Start 1165: guest_np_cpp_web_api_friends
1164/7585 Test #1164: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.12 sec
          Start 1166: guest_np_cpp_web_api_signed_out
1165/7585 Test #1166: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.13 sec
          Start 1167: guest_np_cpp_web_api_offline
1166/7585 Test #1165: guest_np_cpp_web_api_friends .......
```
