# #24439 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45336464851
head 79b6d206a0 merged into main 61ab0babb5 as df6e61c7b3; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 1 in 622s, failed targets 1; run 1: 99% tests passed, 3 tests failed out of 6841; run 2: 99% tests passed, 4 tests failed out of 6841
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_icu_locale_core
failed in one of the two runs only (not counted): guest_memory

## build errors
```
FAILED: [code=1] core/libs/prx/libSceIcu/CMakeFiles/guest_icu_locale_core_tests.dir/__/__/tests/GuestIcuLocaleCore.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceIcu/CMakeFiles/guest_icu_locale_core_tests.dir/__/__/tests/GuestIcuLocaleCore.cpp.obj -MF core\libs\prx\libSceIcu\CMakeFiles\guest_icu_locale_core_tests.dir\__\__\tests\GuestIcuLocaleCore.cpp.obj.d -o core/libs/prx/libSceIcu/CMakeFiles/guest_icu_locale_core_tests.dir/__/__/tests/GuestIcuLocaleCore.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestIcuLocaleCore.cpp
D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestIcuLocaleCore.cpp: In function 'void {anonymous}::RequireRejected(TAction)':
D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestIcuLocaleCore.cpp:144:41: error: expected unqualified-id before '&' token [-Wtemplate-body]
  144 |     } catch (const std::invalid_argument&) {
      |                                         ^
D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestIcuLocaleCore.cpp:144:41: error: expected ')' before '&' token [-Wtemplate-body]
  144 |     } catch (const std::invalid_argument&) {
      |             ~                           ^
```

## failure output
```
4194/6841 Test #4209: guest_icu_locale_core .....................................................................................................***Not Run   0.00 sec
          Start 4210: guest_icu_terminate_buffer
4195/6841 Test #4208: guest_icu_script_code .....................................................................................................   Passed    0.05 sec
          Start 4211: guest_icu_locale
4196/6841 Test #4210: guest_icu_terminate_buffer ................................................................................................   Passed    0.04 sec
          Start 4212: guest_icu_version_extents
4197/6841 Test #4211: guest_icu_locale ..........................................................................................................   Passed    0.04 sec
          Start 4213: guest_icu_character_digits
4198/6841 Test #4212: guest_icu_version_extents .................................................................................................   Passed    0.05 sec
          Start 4214: guest_icu_utf8
4199/6841 Test #4213: guest_icu_character_digits ................................................................................................   Passed    0.05 sec
          Start 4215: guest_icu_cstring
4200/6841 Test #4215: guest_icu_cstring .........................................................................................................   Passed    0.06 sec
          Start 4216: guest_icu_converter_callbacks
4201/6841 Test #4216: guest_icu_converter_callbacks .............................................................................................   Passed    0.07 sec
          Start 4217: guest_icu_converter_write_sub
4202/6841 Test #4214: guest_icu_utf8 ............................................................................................................   Passed    0.17 sec
          Start 4218: guest_icu_utf16_search
4203/6841 Test #4217: guest_icu_converter_write_sub .............................................................................................   Passed    0.05 sec
          Start 4219: guest_icu_version
4204/6841 Test #4219: guest_icu_version .........................................................................................................   Passed    0.05 sec
          Start 4220: guest_icu_numeric
4205/6841 Test #4220: guest_icu_numeric .........................................................................................................   Passed    0.06 sec
          Start 4221: guest_icu_error_name
4206/6841 Test #4218: guest_icu_utf16_search ....................................................................................................   Passed    0.14 sec
          Start 4222: guest_icu_constrained_field_position
--
   1/6841 Test #4209: guest_icu_locale_core .....................................................................................................***Not Run   0.00 sec
          Start 5779: video_out_host_fullscreen_window
          Start 2974: agc_driver_pm4_replay
          Start 3618: agc_shader_replay_requests
          Start 3926: guest_ces_wide_module
   2/6841 Test #3618: agc_shader_replay_requests ................................................................................................   Passed    0.05 sec
          Start 3925: guest_ces_wide
   3/6841 Test #5779: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 69456
    #0 0x00007ffa82181dd8 libc.prx+0x41dd8
6269/6841 Test #6288: guest_memory ..............................................................................................................   Passed    3.45 sec
          Start 6298: guest_flexible_memory_missing
6270/6841 Test #6298: guest_flexible_memory_missing .............................................................................................   Passed    0.04 sec
          Start 6299: guest_flexible_memory_invalid
6271/6841 Test #6275: guest_kqueue ..............................................................................................................   Passed    4.78 sec
          Start 6300: guest_flexible_memory_declared_from_flexible
6272/6841 Test #6296: guest_flexible_memory_limited .............................................................................................   Passed    2.14 sec
          Start 6301: guest_flexible_memory_limited_from_flexible
6273/6841 Test #6297: guest_flexible_memory_none ................................................................................................   Passed    2.12 sec
          Start 6302: guest_flexible_memory_none_from_flexible
6274/6841 Test #6299: guest_flexible_memory_invalid .............................................................................................   Passed    2.10 sec
          Start 6303: guest_system_flexible_memory
6275/6841 Test #6303: guest_system_flexible_memory ..............................................................................................   Passed    0.04 sec
          Start 6304: guest_page_table_stats
6276/6841 Test #6304: guest_page_table_stats ....................................................................................................   Passed    0.04 sec
          Start 6305: guest_mlock
6277/6841 Test #6305: guest_mlock .....................................
```
