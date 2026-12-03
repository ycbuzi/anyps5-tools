# #26521 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47026366280
head b3f0fe1a51 merged into main 6a7918a6bc as be3dd0fa44; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 1 in 1243s, failed targets 1; run 1: 99% tests passed, 5 tests failed out of 7512; run 2: 99% tests passed, 5 tests failed out of 7512
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_driver_pm4_replay agc_driver_pm4_replay_tool

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/agc_pm4_replay.exe 
C:\Windows\system32\cmd.exe /C "cd . && C:\winlibs\mingw64\bin\g++.exe -O3 -DNDEBUG -municode core/libs/prx/libSceAgcDriver/CMakeFiles/agc_pm4_replay.dir/tools/Pm4Replay.cpp.obj core/libs/prx/libSceAgcDriver/CMakeFiles/agc_pm4_replay.dir/tools/Pm4Analysis.cpp.obj -o core\libs\prx\libSceAgcDriver\agc_pm4_replay.exe -Wl,--out-implib,core\libs\prx\libSceAgcDriver\libagc_pm4_replay.dll.a -Wl,--major-image-version,0,--minor-image-version,0  core/libs/libs/implib/liblibSceAgcDriver.dll.a  core/libs/libs/implib/liblibc.dll.a  -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32 && C:\Windows\system32\cmd.exe /C "cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceAgcDriver && C:\winlibs\mingw64\bin\objcopy.exe --rename-section .eh_frame=.ehfram --rename-section .eh_fram=.ehfram D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAgcDriver/agc_pm4_replay.exe && cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceAgcDriver && C:\winlibs\mingw64\bin\cmake.exe -E copy_if_different C:/winlibs/mingw64/bin/libgcc_s_seh-1.dll C:/winlibs/mingw64/bin/libstdc++-6.dll C:/winlibs/mingw64/bin/libwinpthread-1.dll D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAgcDriver""
Error copying file (if different) from "C:/winlibs/mingw64/bin/libgcc_s_seh-1.dll" to "D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAgcDriver": No such file or directory
[4609/12948] Generating generated-tests/DrawRecipeBuffers_spv.h
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/shaders/DrawRecipeBuffers.frag
[4610/12948] Generating generated-tests/Cover_frag_spv.h
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/shaders/Cover.frag
[4611/12948] Generating generated-tests/DrawRecipeData_spv.h
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/shaders/DrawRecipeBuffers.frag
```

## failure output
```
2/7512 Test #3282: agc_driver_pm4_replay .....................................................................................................***Not Run   0.00 sec
          Start 4050: agc_shader_replay_requests
          Start    1: shader_cache_file_read
          Start    2: request_serializer
          Start    3: shader_ir_use_rewrite
   3/7512 Test    #1: shader_cache_file_read ....................................................................................................   Passed    0.03 sec
          Start    4: shader_ssa_pass_reads
   4/7512 Test    #2: request_serializer ........................................................................................................   Passed    0.03 sec
          Start    5: shader_image_overwrite_proof
   5/7512 Test    #4: shader_ssa_pass_reads .....................................................................................................   Passed    0.02 sec
          Start    6: pad_command_file
   6/7512 Test    #5: shader_image_overwrite_proof ..............................................................................................   Passed    0.02 sec
          Start    7: pad_recording
   7/7512 Test    #6: pad_command_file ..........................................................................................................   Passed    0.02 sec
          Start    8: pad_input_script
   8/7512 Test    #7: pad_recording .............................................................................................................   Passed    0.02 sec
          Start    9: mingw_host_only_test_targets
   9/7512 Test    #8: pad_input_script ..........................................................................................................   Passed    0.02 sec
          Start   10: patch_lib_atrac9
  10/7512 Test #4050: agc_shader_replay_requests ................................................................................................   Passed    0.12 sec
          Start   11: build_changed_guest_tests
  11/7512 Test    #3: shader_ir_use_rewrite .....................................................................................................   Passed    0.20 sec
          Start   12: shader_cache_native_paths
  12/7512 Test   #10: patch_lib_atrac9 ..........................................................................................................   Passed    0.47 sec
          Start   13: shader_cache_runtime_sources
  13/7512 Test   #12: shader_cache_native_paths .................................................................................................   Passed    0.83 sec
--
   1/7512 Test #3282: agc_driver_pm4_replay .....................................................................................................***Not Run   0.00 sec
          Start 3283: agc_driver_pm4_replay_tool
Failed test dependencies: agc_driver_pm4_replay
   2/7512 Test #3283: agc_driver_pm4_replay_tool ................................................................................................***Not Run   0.00 sec
          Start 6393: video_out_host_fullscreen_window
          Start 6726: guest_cpu_time_clocks
          Start 4050: agc_shader_replay_requests
          Start 4371: guest_ces_wide_module
   3/7512 Test #4050: agc_shader_replay_requests ................................................................................................   Passed    0.23 sec
          Start 4370: guest_ces_wide
   4/7512 Test #6393: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.26 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
3276/7512 Test #3283: agc_driver_pm4_replay_tool ................................................................................................***Not Run   0.00 sec
          Start 3287: agc_driver_prepared_shaders_indirect
3277/7512 Test #3287: agc_driver_prepared_shaders_indirect ......................................................................................***Skipped   0.01 sec
          Start 3288: agc_driver_prepared_shaders_uncached
3278/7512 Test #3288: agc_driver_prepared_shaders_uncached ......................................................................................***Skipped   0.01 sec
          Start 3289: agc_driver_prepared_shaders_debug
3279/7512 Test #3289: agc_driver_prepared_shaders_debug .........................................................................................***Skipped   0.01 sec
          Start 3290: agc_driver_prepared_shaders_debug_failure
3280/7512 Test #3290: agc_driver_prepared_shaders_debug_failure .................................................................................***Skipped   0.01 sec
          Start 3291: agc_driver_prepared_shaders_deferred
3281/7512 Test #3291: agc_driver_prepared_shaders_deferred ......................................................................................***Skipped   0.01 sec
          Start 3292: agc_driver_prepared_shaders_deferred_undecodable
3282/7512 Test #3292: agc_driver_prepared_shaders_deferred_undecodable ..........................................................................***Skipped   0.01 sec
          Start 3293: agc_driver_prepared_shaders_registered_workgroup
3283/7512 Test #3293: agc_driver_prepared_shaders_registered_workgroup ..........................................................................***Skipped   0.01 sec
          Start 3294: agc_driver_prepared_shaders_registered_workgroup_sync
3284/7512 Test #3294: agc_driver_prepared_sha
```
