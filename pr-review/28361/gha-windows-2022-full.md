# #28361 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head 307d9f3fe7 merged into main b3c7769bc5 as 2a37134fd9; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 2179s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7488; run 2: 99% tests passed, 4 tests failed out of 7488
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: patched_libraries

## failure output
```
6681/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6e8d918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 8152
    #0 0x00007fff7b281f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fff7b282125 libc.prx+0x42125
    [rsp+0x28] 0x00007fffa1aa402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffa1eabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffa1eacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e8d938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fffa4092550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6e8d9176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6e8d91da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6e8d913ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6e8d91080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fffa32e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fffa40bedcb ntdll.dll+0x7edcb
  all threads:
  thread 1392 '': rip 0x00007fffa40e3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018df678 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffa404b77f ntdll.dll+0xb77f
      0x00007fffa32e4f80 KERNEL32.DLL+0x14f80
      0x00007fffa40bedcb ntdll.dll+0x7edcb
  thread 6932 '': rip 0x00007fffa40e3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001adfaa8 rbp 0x0000000000000000
--
   6/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6e8d918e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 123400
    #0 0x00007fff7fea1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fff7fea2125 libc.prx+0x42125
    [rsp+0x28] 0x00007fffa1aa402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffa1eabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffa1eacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e8d938d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fffa4092550 ntdll.dll+0x52550
1043/7488 Test #1044: patched_libraries .........................................................................................................***Failed    0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
libSceNpManager.prx: LoadLibraryEx failed with error 127
libSceNpRemotePlaySessionSignaling.prx: LoadLibraryEx failed with error 127
libSceNpSessionSignaling.prx: LoadLibraryEx failed with error 127
410 patched libraries loaded, 3 failed

          Start 1045: nid_elf_layout
1044/7488 Test #1045: nid_elf_layout ............................................................................................................   Passed    0.23 sec
          Start 1046: guest_appinstutil_declarations
1045/7488 Test #1046: guest_appinstutil_declarations ............................................................................................   Passed    0.13 sec
          Start 1047: guest_kernel_sys_pwrite
1046/7488 Test #1047: guest_kernel_sys_pwrite ...................................................................................................   Passed    0.15 sec
          Start 1048: guest_kernel_sys_pwrite_patched
1047/7488 Test #1041: nid_patch_dependencies_helper .............................................................................................   Passed    1.76 sec
          Start 1049: guest_media_framework_interface_catalog_exports
1048/7488 Test #1048: guest_kernel_sys_pwrite_patched ...........................................................................................   Passed    0.13 sec
          Start 1050: guest_kernel_sys
1049/7488 Test #1049: guest_media_framework_interface_catalog_exports ...........................................................................   Passed    0.10 sec
          Start 1051: guest_kernel_sys_substituted_drive
1050/7488 Test #1051: guest_kernel_sys_substituted_drive ........................................................................................   Passed    0.09 sec
          Start 1052: guest_kernel_sys_vm_map_timestamp
1051/7488 Test #1052: guest_kernel_sys_vm_map_timestamp .........................................................................................   Passed    0.11 sec
          Start 1053: guest_kernel_sys_thread_defaults
1052/7488 Test #1053: guest_kernel_sys_thread_defaults .....................................................................
```
