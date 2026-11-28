# #27137 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45567747918
head 620aa928a9 merged into main bdd2c6fa94 as bf88f7986f; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 1 in 2461s, failed targets 1; run 1: 99% tests passed, 3 tests failed out of 6977; run 2: 99% tests passed, 4 tests failed out of 6977
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_vorbis_dec
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## build errors
```
FAILED: [code=1] core/libs/prx/libSceVorbisDec/CMakeFiles/guest_vorbis_dec_tests.dir/__/__/tests/GuestVorbisDec.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DOV_EXCLUDE_STATIC_CALLBACKS -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/vorbis/include -ID:/a/AnyPS5/AnyPS5/3rdparty/ogg/include -ID:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceVorbisDec/ogg/include -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceVorbisDec/CMakeFiles/guest_vorbis_dec_tests.dir/__/__/tests/GuestVorbisDec.cpp.obj -MF core\libs\prx\libSceVorbisDec\CMakeFiles\guest_vorbis_dec_tests.dir\__\__\tests\GuestVorbisDec.cpp.obj.d -o core/libs/prx/libSceVorbisDec/CMakeFiles/guest_vorbis_dec_tests.dir/__/__/tests/GuestVorbisDec.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp
D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp: In destructor '{anonymous}::TestGuestPointers(const std::vector<unsigned char>&)::HookGuard::~HookGuard()':
D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp:730:13: error: 'GuestArenaSetHostReadHook_nid_no_patch' was not declared in this scope; did you mean 'GuestArena::GuestArenaSetHostReadHook_nid_no_patch'?
  730 |             GuestArenaSetHostReadHook_nid_no_patch(nullptr);
      |             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
      |             GuestArena::GuestArenaSetHostReadHook_nid_no_patch
In file included from D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp:4:
D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/GuestArena.hpp:105:6: note: 'GuestArena::GuestArenaSetHostReadHook_nid_no_patch' declared here
```

## failure output
```
6209/6977 Test #6223: guest_cpu_time_clocks .....................................................................................................   Passed    1.37 sec
          Start 6226: guest_kernel_convert_time
6210/6977 Test #6226: guest_kernel_convert_time .................................................................................................   Passed    0.29 sec
          Start 6227: guest_kernel_sys_time
6211/6977 Test #6222: guest_getitimer ...........................................................................................................   Passed    2.22 sec
6212/6977 Test #6227: guest_kernel_sys_time .....................................................................................................   Passed    0.53 sec
          Start 6228: guest_kernel_gettimeofday
          Start 6229: guest_thread_cpu_clock
6213/6977 Test #6225: guest_freebsd_clocks ......................................................................................................   Passed    0.99 sec
          Start 6230: guest_kernel_clock
6214/6977 Test #6228: guest_kernel_gettimeofday .................................................................................................   Passed    0.27 sec
          Start 6231: guest_socket_descriptor_flags
6215/6977 Test #6230: guest_kernel_clock ........................................................................................................   Passed    0.19 sec
          Start 6232: guest_nanosleep
6216/6977 Test #6231: guest_socket_descriptor_flags .............................................................................................   Passed    0.66 sec
          Start 6233: guest_nanosleep_timer_self_test
6217/6977 Test #6232: guest_nanosleep ...........................................................................................................   Passed    0.80 sec
          Start 6234: guest_sleep_wake
6218/6977 Test #6168: guest_sandbox_certificate_race ............................................................................................   Passed   17.74 sec
          Start 6235: guest_sleep_wake_coarse
6219/6977 Test #6229: guest_thread_cpu_clock ....................................................................................................   Passed    2.23 sec
          Start 6236: guest_clock_pause
6220/6977 Test #6234: guest_sleep_wake ..........................................................................................................   Passed    1.12 sec
          Start 6237: guest_clock_pause_scaled
6221/6977 Test #6235: guest_sleep_wake_coarse ...................................................................................................   Passed    0.21 sec
          Start 6238: guest_nanosleep_long_request
--
 423/6977 Test #6223: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6538a18e0 arg=0000000000000000 self=0000000001019450
FATAL: abort() (SIGABRT) on thread 75820
    #0 0x00007ff900d51c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ff900d51ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ff926ec402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff926c8bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff926c8cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6538a38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff929612550 ntdll.dll+0x52550
5968/6977 Test #5994: guest_vorbis_dec ..........................................................................................................***Not Run   0.00 sec
          Start 5995: guest_vr_hand
5969/6977 Test #5993: guest_voice_qos_app_type_0x10000000 .......................................................................................   Passed    0.10 sec
          Start 5996: guest_vr_service_dialog
5970/6977 Test #5957: guest_video_out_host_resolution_width_only ................................................................................***Skipped   0.25 sec
          Start 5958: guest_video_out_host_resolution_four_k
5971/6977 Test #5995: guest_vr_hand .............................................................................................................   Passed    0.10 sec
          Start 5997: guest_vr_setup_dialog
5972/6977 Test #5996: guest_vr_service_dialog ...................................................................................................   Passed    0.11 sec
          Start 5998: guest_vr_tracker2
5973/6977 Test #5997: guest_vr_setup_dialog .....................................................................................................   Passed    0.09 sec
          Start 5999: guest_vr_tracker2_unnamed
5974/6977 Test #5958: guest_video_out_host_resolution_four_k ....................................................................................***Skipped   0.27 sec
          Start 5959: guest_video_out_host_resolution_malformed
5975/6977 Test #5999: guest_vr_tracker2_unnamed .................................................................................................   Passed    0.12 sec
          Start 6000: guest_web_browser_dialog
5976/6977 Test #6000: guest_web_browser_dialog ..................................................................................................   Passed    0.08 sec
          Start 6001: guest_web_browser_dialog_cookies
5977/6977 Test #6001: guest_web_browser_dialog_cookies ..........................
```
