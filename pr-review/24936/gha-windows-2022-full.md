# #24936 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46461643027
head 1fd75ef4b1 merged into main 9a1d772cf1 as e52101db5a; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1204s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7492; run 2: 99% tests passed, 4 tests failed out of 7492
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks prx_thread_local_destructors

## failure output
```
6685/7492 Test #6706: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.27 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff648cc18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5696
    #0 0x00007ffb9c5d1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb9c5d2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffbcba4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbcbdebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffbcbdecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff648cc38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffbce252550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff648cc176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff648cc1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff648cc13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff648cc1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffbcd7b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffbce27edcb ntdll.dll+0x7edcb
  all threads:
  thread 2524 '': rip 0x00007ffbce2a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000b0faa8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffbce20b77f ntdll.dll+0xb77f
      0x00007ffbcd7b4f80 KERNEL32.DLL+0x14f80
      0x00007ffbce27edcb ntdll.dll+0x7edcb
  thread 5156 '': rip 0x00007ffbce2a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000d0fa98 rbp 0x0000000000000000
--
   5/7492 Test #6706: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff648cc18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122432
    #0 0x00007ffb9db31f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb9db32125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffbcba4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbcbdebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffbcbdecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff648cc38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffbce252550 ntdll.dll+0x52550
1188/7492 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   22.48 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddressSanitizer.prx: _ZN4Asan7Runtime19ReportRangesOverlapEPKcyyyyyyy registers a thread_local destructor
    libSceAddressSanitizer.prx: _ZN4Asan7Runtime12_GLOBAL__N_1L13CurrentThreadEv registers a thread_local destructor



          Start 1190: guest_gnm_neo_default_state
1189/7492 Test #1188: guest_gnm_neo_shaders .....................................................................................................   Passed    0.12 sec
          Start 1191: guest_division_prx_abi
1190/7492 Test #1189: guest_agc_driver_unknown ..................................................................................................   Passed    0.14 sec
          Start 1192: guest_legacy_freetype_new_glyph
1191/7492 Test #1191: guest_division_prx_abi ....................................................................................................   Passed    0.13 sec
          Start 1193: guest_legacy_freetype_new_glyph_nid
1192/7492 Test #1192: guest_legacy_freetype_new_glyph ...........................................................................................   Passed    0.14 sec
          Start 1194: guest_freetype_curve_bounds
1193/7492 Test #1190: guest_gnm_neo_default_state ...............................................................................................   Passed    0.23 sec
          Start 1195: guest_webrtc_file_wrapper
1194/7492 Test #1195: guest_webrtc_file_wrapper .................................................................................................   Passed    0.14 sec
          Start 1196: guest_np_partner_subscription
1195/7492 Test #1196: guest_np_partner_subscription .............................................................................................   Passed    0.02 sec
          Start 1197: guest_front_panel_display
1196/7492 Test #1197: guest_front_panel_display .................................................................................................   Passed    0.02 sec
--
   6/7492 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   14.30 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddr
```
