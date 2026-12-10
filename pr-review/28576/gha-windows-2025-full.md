# #28576 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48360778954
head 7d35b3b4c4 merged into main f863b89695 as 5d90d74a04; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1883s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8384; run 2: 99% tests passed, 1 tests failed out of 8384
failing on main too: guest_software_version_missing
new failures: prx_thread_local_destructors

## failure output
```
7664/8384 Test #7696: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 526 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 6120
    #0 0x00007ffc58007be8 libc.prx+0x47be8
    #1 0x00007ffc5822e779 libc.prx+0x26e779
    #2 0x00000000013ff580
  stack return address candidates:
    [rsp+0x8] 0x00007ffc58007e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffc7ac232d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007ffc7ac619a9 ucrtbase.dll+0xc19a9
    [rsp+0xc8] 0x00007ffc7ac44ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff7d0963495 guest_software_version_tests.exe+0x3495
    [rsp+0x1b8] 0x00007ffc7d715d26 ntdll.dll+0x15d26
    [rsp+0x278] 0x00007ffc7abb43a1 ucrtbase.dll+0x143a1
    [rsp+0x378] 0x00007ff7d096176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff7d0961948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x00007ff7d09613ba guest_software_version_tests.exe+0x13ba
    [rsp+0x458] 0x00007ff7d0961080 guest_software_version_tests.exe+0x1080
    [rsp+0x498] 0x00007ffc7cb4dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x4c8] 0x00007ffc7d73f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 3436 '': rip 0x00007ffc7d865f04 ntdll.dll+0x165f04 rsp 0x00000000018bfb78 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc7d784945 ntdll.dll+0x84945
      0x00007ffc7cb4dd37 KERNEL32.DLL+0x2dd37
--
   1/8384 Test #7696: guest_software_version_missing ............................................................................................   Passed    0.05 sec
          Start   30: pr_overlap_tools
   2/8384 Test #4717: agc_shader_replay_requests ................................................................................................   Passed    0.04 sec
          Start   43: progress_prs
   3/8384 Test #3824: agc_driver_pm4_replay .....................................................................................................   Passed    0.43 sec
          Start  972: test_executable_manifests
   4/8384 Test #1451: prx_thread_local_destructors ..............................................................................................***Failed   15.33 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceJsc.prx: _ZN3WTF14AtomStringImpl3addEPKh registers a thread_local destructor
    libSceJsc.prx: _ZN3WTF14AtomStringImpl3addEPKDs registers a thread_local destructor
1476/8384 Test #1451: prx_thread_local_destructors ..............................................................................................***Failed   15.40 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceJsc.prx: _ZN3WTF14AtomStringImpl3addEPKh registers a thread_local destructor
    libSceJsc.prx: _ZN3WTF14AtomStringImpl3addEPKDs registers a thread_local destructor
    libSceJsc.prx: _ZN3WTF11Persistence5CoderINS_10AtomStringEE6decodeERNS0_7DecoderE registers a thread_local destructor



          Start 1478: guest_kernel_sys_development_mode
1477/8384 Test #1477: guest_kernel_sys_swapcontext ..............................................................................................   Passed    0.05 sec
          Start 1479: guest_acm
1478/8384 Test #1478: guest_kernel_sys_development_mode .........................................................................................   Passed    0.04 sec
          Start 1480: guest_bemp2sys_decoder_release
1479/8384 Test #1479: guest_acm .................................................................................................................   Passed    0.04 sec
          Start 1481: guest_gnm_neo_embedded
1480/8384 Test #1480: guest_bemp2sys_decoder_release ............................................................................................   Passed    0.04 sec
          Start 1482: guest_np_game_intent
1481/8384 Test #1481: guest_gnm_neo_embedded ....................................................................................................   Passed    0.03 sec
          Start 1483: guest_sdma
1482/8384 Test #1483: guest_sdma ................................................................................................................   Passed    0.05 sec
          Start 1484: guest_gnm_neo_shaders
1483/8384 Test #1484: guest_gnm_neo_shaders .....................................................................................................   Passed    0.03 sec
          Start 1485: guest_agc_driver_unknown
--
   4/8384 Test #1451: prx_thread_local_destructors ..............................................................................................***Failed   15.33 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceJsc.prx: _ZN3WTF14AtomStringImpl3addEPKh registers a thread_local destructor
    libSceJsc.prx: _ZN3WTF14AtomStringImpl3addEPKDs registers a thread_local destructor
    libSceJsc.prx: _ZN3WTF11Persistence5CoderINS_10AtomStringEE6decodeERNS0_7DecoderE registers a thread_local destructor



          
```
