# #24439 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45336464851
head 79b6d206a0 merged into main 61ab0babb5 as c12fa04cf4; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 1 in 1398s, failed targets 1; run 1: 99% tests passed, 1 tests failed out of 6841; run 2: 99% tests passed, 1 tests failed out of 6841
failing on main too: none
new failures: guest_icu_locale_core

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
4195/6841 Test #4210: guest_icu_terminate_buffer ................................................................................................   Passed    0.05 sec
          Start 4211: guest_icu_locale
4196/6841 Test #4211: guest_icu_locale ..........................................................................................................   Passed    0.04 sec
          Start 4212: guest_icu_version_extents
4197/6841 Test #4212: guest_icu_version_extents .................................................................................................   Passed    0.05 sec
          Start 4213: guest_icu_character_digits
4198/6841 Test #4213: guest_icu_character_digits ................................................................................................   Passed    0.04 sec
          Start 4214: guest_icu_utf8
4199/6841 Test #4214: guest_icu_utf8 ............................................................................................................   Passed    0.37 sec
          Start 4215: guest_icu_cstring
4200/6841 Test #4215: guest_icu_cstring .........................................................................................................   Passed    0.09 sec
          Start 4216: guest_icu_converter_callbacks
4201/6841 Test #4216: guest_icu_converter_callbacks .............................................................................................   Passed    0.07 sec
          Start 4217: guest_icu_converter_write_sub
4202/6841 Test #4217: guest_icu_converter_write_sub .............................................................................................   Passed    0.05 sec
          Start 4218: guest_icu_utf16_search
4203/6841 Test #4218: guest_icu_utf16_search ....................................................................................................   Passed    0.21 sec
          Start 4219: guest_icu_version
4204/6841 Test #4219: guest_icu_version .........................................................................................................   Passed    0.05 sec
          Start 4220: guest_icu_numeric
4205/6841 Test #4220: guest_icu_numeric .........................................................................................................   Passed    0.05 sec
          Start 4221: guest_icu_error_name
4206/6841 Test #4221: guest_icu_error_name ......................................................................................................   Passed    0.04 sec
          Start 4222: guest_icu_constrained_field_position
--
   1/6841 Test #4209: guest_icu_locale_core .....................................................................................................***Not Run   0.00 sec
          Start  921: public_headers
   2/6841 Test  #921: public_headers ............................................................................................................   Passed   10.97 sec
          Start 2974: agc_driver_pm4_replay
          Start 3618: agc_shader_replay_requests
          Start 3925: guest_ces_wide
          Start 3926: guest_ces_wide_module
   3/6841 Test #3618: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start 2693: agc_driver_graphics
   4/6841 Test #2974: agc_driver_pm4_replay .....................................................................................................   Passed    0.41 sec
          Start 2682: agc_graphics_profile_draw
   5/6841 Test #2693: agc_driver_graphics .......................................................................................................   Passed   39.52 sec
          Start  218: test_registration
```
