# #24936 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48303779119
head 87a92d1160 merged into main 1e0df5eb2a as 1bfaf946a3; runner win25-vs2026 20261207.335.1; WinLibs GCC 15.2.0
build rc 0 in 1453s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8376; run 2: 99% tests passed, 1 tests failed out of 8376
failing on main too: guest_software_version_missing
new failures: prx_thread_local_destructors

## failure output
```
7658/8376 Test #7690: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 524 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 2648
    #0 0x00007fffd02d7be8 libc.prx+0x47be8
    #1 0x00007fffd04fe779 libc.prx+0x26e779
    #2 0x0000000000fff620
  stack return address candidates:
    [rsp+0x8] 0x00007fffd02d7e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007fffebf032d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007fffebf419a9 ucrtbase.dll+0xc19a9
    [rsp+0xc8] 0x00007fffebf24ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff614cf3495 guest_software_version_tests.exe+0x3495
    [rsp+0x1b8] 0x00007fffee555d26 ntdll.dll+0x15d26
    [rsp+0x278] 0x00007fffebe943a1 ucrtbase.dll+0x143a1
    [rsp+0x378] 0x00007ff614cf176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff614cf1948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x00007ff614cf13ba guest_software_version_tests.exe+0x13ba
    [rsp+0x458] 0x00007ff614cf1080 guest_software_version_tests.exe+0x1080
    [rsp+0x498] 0x00007fffed1ddd37 KERNEL32.DLL+0x2dd37
    [rsp+0x4c8] 0x00007fffee57f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 1388 '': rip 0x00007fffee6a5f04 ntdll.dll+0x165f04 rsp 0x000000000143fb08 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffee5c4945 ntdll.dll+0x84945
      0x00007fffed1ddd37 KERNEL32.DLL+0x2dd37
--
   2/8376 Test #7690: guest_software_version_missing ............................................................................................   Passed    0.06 sec
          Start   30: pr_overlap_tools
   3/8376 Test #3823: agc_driver_pm4_replay .....................................................................................................   Passed    0.51 sec
          Start  972: test_executable_manifests
   4/8376 Test #1451: prx_thread_local_destructors ..............................................................................................***Failed   16.34 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddressSanitizer.prx: _ZN4Asan7Runtime19ReportRangesOverlapEPKcyyyyyyy registers a thread_local destructor
    libSceAddressSanitizer.prx: _ZN4Asan7Runtime12_GLOBAL__N_1L13CurrentThreadEv registers a thread_local destructor


1518/8376 Test #1451: prx_thread_local_destructors ..............................................................................................***Failed   16.31 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddressSanitizer.prx: _ZN4Asan7Runtime19ReportRangesOverlapEPKcyyyyyyy registers a thread_local destructor
    libSceAddressSanitizer.prx: _ZN4Asan7Runtime12_GLOBAL__N_1L13CurrentThreadEv registers a thread_local destructor



          Start 1520: guest_libcxx_condition
1519/8376 Test #1520: guest_libcxx_condition ....................................................................................................   Passed    0.12 sec
          Start 1521: guest_sigvec
1520/8376 Test #1521: guest_sigvec ..............................................................................................................   Passed    0.06 sec
          Start 1522: guest_std_atomic_wait
1521/8376 Test #1522: guest_std_atomic_wait .....................................................................................................   Passed    0.04 sec
          Start 1523: guest_std_atomic_wait_kernel
1522/8376 Test #1516: guest_radix64 .............................................................................................................   Passed    0.57 sec
          Start 1524: guest_libcxx_recursive_mutex
1523/8376 Test #1524: guest_libcxx_recursive_mutex ..............................................................................................   Passed    0.08 sec
          Start 1525: libc_floating_point_contraction
1524/8376 Test #1525: libc_floating_point_contraction ...........................................................................................   Passed    0.15 sec
          Start 1526: run_report
1525/8376 Test #1523: guest_std_atomic_wait_kernel ..............................................................................................   Passed    0.52 sec
          Start 1527: run_report_revision
1526/8376 Test #1519: guest_bounded_copy_blocks .................................................................................................   Passed    1.40 sec
--
   4/8376 Test #1451: prx_thread_local_destructors ..............................................................................................***Failed   16.34 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddressSanitizer.prx: _ZN4Asan7Runtime19ReportRangesOverlapEPKcyyyyyyy registers a thread_local destructor
    libSceAddressSanitizer.prx: _ZN4Asan7Runtime12_GLOBAL__N_1L13CurrentThreadEv registers a thread_local destructor



          Start  203: performance_bisect
   5/8376 Test   #30: pr_overlap_tools ............................
```
