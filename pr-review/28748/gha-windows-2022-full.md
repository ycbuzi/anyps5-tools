# #28748 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47083020700
head fb9e1f8567 merged into main 6bca7f558a as 1328f0dff7; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 1 in 1048s, failed targets 1; run 1: 99% tests passed, 3 tests failed out of 7522; run 2: 99% tests passed, 3 tests failed out of 7522
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_icu_right_to_left_data

## build errors
```
FAILED: [code=1] core/libs/prx/libSceIcu/CMakeFiles/guest_icu_right_to_left_data_tests.dir/tests/RightToLeftData.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DU_STATIC_IMPLEMENTATION -ID:/a/AnyPS5/AnyPS5/core/libs -isystem D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceIcu/CMakeFiles/guest_icu_right_to_left_data_tests.dir/tests/RightToLeftData.cpp.obj -MF core\libs\prx\libSceIcu\CMakeFiles\guest_icu_right_to_left_data_tests.dir\tests\RightToLeftData.cpp.obj.d -o core/libs/prx/libSceIcu/CMakeFiles/guest_icu_right_to_left_data_tests.dir/tests/RightToLeftData.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceIcu/tests/RightToLeftData.cpp
In file included from D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common/unicode/platform.h:25,
                 from D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common/unicode/ptypes.h:46,
                 from D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common/unicode/umachine.h:46,
                 from D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common/unicode/utypes.h:38,
                 from D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common/unicode/udata.h:22,
                 from D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common/ucmndata.h:30,
                 from D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceIcu/tests/RightToLeftData.cpp:3:
```

## failure output
```
4736/7522 Test #4755: guest_icu_right_to_left_data ..............................................................................................***Not Run   0.00 sec
          Start 4756: guest_icu_array_comparators
4737/7522 Test #4754: guest_icu_right_to_left ...................................................................................................   Passed    0.11 sec
          Start 4757: guest_icu_list
4738/7522 Test #4753: guest_icu_open_standard_names_full ........................................................................................   Passed    0.19 sec
          Start 4758: guest_icu_ascii_strings
4739/7522 Test #4756: guest_icu_array_comparators ...............................................................................................   Passed    0.19 sec
          Start 4759: guest_icu_hash
4740/7522 Test #4757: guest_icu_list ............................................................................................................   Passed    0.11 sec
          Start 4760: guest_icu_mutex
4741/7522 Test #4758: guest_icu_ascii_strings ...................................................................................................   Passed    0.19 sec
          Start 4761: guest_icu_locale_keys
4742/7522 Test #4759: guest_icu_hash ............................................................................................................   Passed    0.29 sec
          Start 4762: guest_icu_converter_package
4743/7522 Test #4761: guest_icu_locale_keys .....................................................................................................   Passed    0.19 sec
          Start 4763: guest_icu_field_position_iterator
4744/7522 Test #4762: guest_icu_converter_package ...............................................................................................   Passed    0.09 sec
          Start 4764: guest_icu_collator_availability_empty
4745/7522 Test #4763: guest_icu_field_position_iterator .........................................................................................   Passed    0.10 sec
          Start 4765: guest_icu_collator_availability_data
4746/7522 Test #4764: guest_icu_collator_availability_empty .....................................................................................   Passed    0.08 sec
          Start 4766: guest_icu_data_swap
4747/7522 Test #4765: guest_icu_collator_availability_data ......................................................................................   Passed    0.09 sec
          Start 4767: guest_icu_availability
4748/7522 Test #4766: guest_icu_data_swap .......................................................................................................   Passed    0.10 sec
          Start 4768: guest_icu_invariant_chars
--
   1/7522 Test #4755: guest_icu_right_to_left_data ..............................................................................................***Not Run   0.00 sec
          Start 6402: video_out_host_fullscreen_window
          Start 3286: agc_driver_pm4_replay
          Start 4055: agc_shader_replay_requests
          Start 6957: guest_file_vector
   2/7522 Test #4055: agc_shader_replay_requests ................................................................................................   Passed    0.17 sec
          Start 4378: guest_ces_wide_module
   3/7522 Test #6402: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 10592
    #0 0x00007ffe74e12398 libc.prx+0x42398
6385/7522 Test #6403: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 4616
    #0 0x00007ffe681e2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffe681e25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffe9718402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe9709bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe9709cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff76a2b182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff76a2bde7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffe9985bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffe99892500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff76a2b176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff76a2b2258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff76a2b13ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff76a2b1080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffe98654f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffe998bedcb ntdll.dll+0x7edcb
    [rsp+0x1c68] 0x00007ffe998dffb0 ntdll.dll+0x9
```
