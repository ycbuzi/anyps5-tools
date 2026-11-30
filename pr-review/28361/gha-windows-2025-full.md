# #28361 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head 307d9f3fe7 merged into main b3c7769bc5 as 7ea95f1ac8; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 1362s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7488; run 2: 99% tests passed, 1 tests failed out of 7488
failing on main too: none
new failures: patched_libraries

## failure output
```
1043/7488 Test #1044: patched_libraries .........................................................................................................***Failed    0.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 517 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
libSceNpManager.prx: LoadLibraryEx failed with error 127
libSceNpRemotePlaySessionSignaling.prx: LoadLibraryEx failed with error 127
libSceNpSessionSignaling.prx: LoadLibraryEx failed with error 127
410 patched libraries loaded, 3 failed

          Start 1045: nid_elf_layout
1044/7488 Test #1045: nid_elf_layout ............................................................................................................   Passed    0.16 sec
          Start 1046: guest_appinstutil_declarations
1045/7488 Test #1046: guest_appinstutil_declarations ............................................................................................   Passed    0.03 sec
          Start 1047: guest_kernel_sys_pwrite
1046/7488 Test #1047: guest_kernel_sys_pwrite ...................................................................................................   Passed    0.04 sec
          Start 1048: guest_kernel_sys_pwrite_patched
1047/7488 Test #1048: guest_kernel_sys_pwrite_patched ...........................................................................................   Passed    0.03 sec
          Start 1049: guest_media_framework_interface_catalog_exports
1048/7488 Test #1049: guest_media_framework_interface_catalog_exports ...........................................................................   Passed    0.02 sec
          Start 1050: guest_kernel_sys
1049/7488 Test #1050: guest_kernel_sys ..........................................................................................................   Passed    0.28 sec
          Start 1051: guest_kernel_sys_substituted_drive
1050/7488 Test #1041: nid_patch_dependencies_helper .............................................................................................   Passed    1.60 sec
          Start 1052: guest_kernel_sys_vm_map_timestamp
1051/7488 Test #1051: guest_kernel_sys_substituted_drive ........................................................................................   Passed    0.03 sec
          Start 1053: guest_kernel_sys_thread_defaults
1052/7488 Test #1052: guest_kernel_sys_vm_map_timestamp .........................................................................................   Passed    0.04 sec
--
   2/7488 Test #1044: patched_libraries .........................................................................................................***Failed    0.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 523 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
libSceNpManager.prx: LoadLibraryEx failed with error 127
libSceNpRemotePlaySessionSignaling.prx: LoadLibraryEx failed with error 127
libSceNpSessionSignaling.prx: LoadLibraryEx failed with error 127
410 patched libraries loaded, 3 failed

          Start 4348: guest_ces_wide_module
   3/7488 Test #3263: agc_driver_pm4_replay .....................................................................................................   Passed    0.25 sec
          Start 4343: guest_ces_unicode
   4/7488 Test #4343: guest_ces_unicode .........................................................................................................   Passed   30.92 sec
          Start 4344: guest_ces_unicode_module
```
