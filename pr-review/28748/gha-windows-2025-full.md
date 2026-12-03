# #28748 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47083020700
head fb9e1f8567 merged into main 6bca7f558a as 8179015f3a; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 1 in 1209s, failed targets 1; run 1: 99% tests passed, 1 tests failed out of 7522; run 2: 99% tests passed, 1 tests failed out of 7522
failing on main too: none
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
4737/7522 Test #4754: guest_icu_right_to_left ...................................................................................................   Passed    0.04 sec
          Start 4757: guest_icu_list
4738/7522 Test #4756: guest_icu_array_comparators ...............................................................................................   Passed    0.04 sec
          Start 4758: guest_icu_ascii_strings
4739/7522 Test #4757: guest_icu_list ............................................................................................................   Passed    0.04 sec
          Start 4759: guest_icu_hash
4740/7522 Test #4758: guest_icu_ascii_strings ...................................................................................................   Passed    0.04 sec
          Start 4760: guest_icu_mutex
4741/7522 Test #4759: guest_icu_hash ............................................................................................................   Passed    0.19 sec
          Start 4761: guest_icu_locale_keys
4742/7522 Test #4761: guest_icu_locale_keys .....................................................................................................   Passed    0.04 sec
          Start 4762: guest_icu_converter_package
4743/7522 Test #4762: guest_icu_converter_package ...............................................................................................   Passed    0.04 sec
          Start 4763: guest_icu_field_position_iterator
4744/7522 Test #4763: guest_icu_field_position_iterator .........................................................................................   Passed    0.04 sec
          Start 4764: guest_icu_collator_availability_empty
4745/7522 Test #4764: guest_icu_collator_availability_empty .....................................................................................   Passed    0.03 sec
          Start 4765: guest_icu_collator_availability_data
4746/7522 Test #4765: guest_icu_collator_availability_data ......................................................................................   Passed    0.03 sec
          Start 4766: guest_icu_data_swap
4747/7522 Test #4766: guest_icu_data_swap .......................................................................................................   Passed    0.08 sec
          Start 4767: guest_icu_availability
4748/7522 Test #4767: guest_icu_availability ....................................................................................................   Passed    0.03 sec
          Start 4768: guest_icu_invariant_chars
--
   1/7522 Test #4755: guest_icu_right_to_left_data ..............................................................................................***Not Run   0.00 sec
          Start  970: public_headers
   2/7522 Test  #970: public_headers ............................................................................................................   Passed    7.81 sec
          Start 3286: agc_driver_pm4_replay
          Start 4055: agc_shader_replay_requests
          Start 6957: guest_file_vector
          Start 4377: guest_ces_wide
   3/7522 Test #4055: agc_shader_replay_requests ................................................................................................   Passed    0.02 sec
          Start 4378: guest_ces_wide_module
   4/7522 Test #3286: agc_driver_pm4_replay .....................................................................................................   Passed    0.32 sec
          Start 6787: guest_pthread_mutex_contention
   5/7522 Test #6787: guest_pthread_mutex_contention ............................................................................................   Passed   44.07 sec
          Start 4374: guest_ces_unicode_module
```
