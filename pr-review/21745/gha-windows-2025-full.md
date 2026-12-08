# #21745 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48025992681
head 7021ca274d merged into main af61cab999 as b9d3c0380b; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 1 in 4012s, failed targets 1; run 1: 99% tests passed, 2 tests failed out of 8229; run 2: 99% tests passed, 2 tests failed out of 8229
failing on main too: none
new failures: agc_driver_pm4_replay agc_driver_pm4_replay_tool

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/agc_pm4_replay.exe 
C:\Windows\system32\cmd.exe /C "cd . && C:\winlibs\mingw64\bin\g++.exe -O3 -DNDEBUG -municode core/libs/prx/libSceAgcDriver/CMakeFiles/agc_pm4_replay.dir/tools/Pm4Replay.cpp.obj core/libs/prx/libSceAgcDriver/CMakeFiles/agc_pm4_replay.dir/tools/Pm4Analysis.cpp.obj -o core\libs\prx\libSceAgcDriver\agc_pm4_replay.exe -Wl,--out-implib,core\libs\prx\libSceAgcDriver\libagc_pm4_replay.dll.a -Wl,--major-image-version,0,--minor-image-version,0  core/libs/libs/implib/liblibSceAgcDriver.dll.a  core/libs/libs/implib/liblibc.dll.a  -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32 && C:\Windows\system32\cmd.exe /C "cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceAgcDriver && C:\winlibs\mingw64\bin\objcopy.exe --rename-section .eh_frame=.ehfram --rename-section .eh_fram=.ehfram D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAgcDriver/agc_pm4_replay.exe && cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceAgcDriver && C:\winlibs\mingw64\bin\cmake.exe -E copy_if_different C:/winlibs/mingw64/bin/libgcc_s_seh-1.dll C:/winlibs/mingw64/bin/libstdc++-6.dll C:/winlibs/mingw64/bin/libwinpthread-1.dll D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAgcDriver""
Error copying file (if different) from "C:/winlibs/mingw64/bin/libwinpthread-1.dll" to "D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAgcDriver": Permission denied
[4802/12703] Generating generated-tests/Cover_vert_spv.h
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/shaders/Cover.vert
[4803/12703] Generating generated-tests/Cover_frag_spv.h
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/shaders/Cover.frag
[4804/12703] Generating generated-tests/BindlessLookup_spv.h
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/shaders/BindlessLookup.comp
```

## failure output
```
2/8229 Test #3737: agc_driver_pm4_replay .....................................................................................................***Not Run   0.00 sec
          Start 4621: agc_shader_replay_requests
          Start    1: shader_cache_file_read
          Start    2: request_serializer
          Start    3: shader_ir_use_rewrite
   3/8229 Test #4621: agc_shader_replay_requests ................................................................................................   Passed    0.04 sec
          Start    4: shader_ssa_pass_reads
   4/8229 Test    #1: shader_cache_file_read ....................................................................................................   Passed    0.04 sec
          Start    5: shader_image_overwrite_proof
   5/8229 Test    #4: shader_ssa_pass_reads .....................................................................................................   Passed    0.02 sec
          Start    6: pad_command_file
   6/8229 Test    #2: request_serializer ........................................................................................................   Passed    0.05 sec
          Start    7: pad_recording
   7/8229 Test    #5: shader_image_overwrite_proof ..............................................................................................   Passed    0.03 sec
          Start    8: pad_input_script
   8/8229 Test    #7: pad_recording .............................................................................................................   Passed    0.02 sec
          Start    9: mingw_host_only_test_targets
   9/8229 Test    #6: pad_command_file ..........................................................................................................   Passed    0.04 sec
          Start   10: patch_lib_atrac9
  10/8229 Test    #8: pad_input_script ..........................................................................................................   Passed    0.03 sec
          Start   11: subprocess_encoding
  11/8229 Test    #3: shader_ir_use_rewrite .....................................................................................................   Passed    0.19 sec
          Start   12: build_changed_guest_tests
  12/8229 Test   #10: patch_lib_atrac9 ..........................................................................................................   Passed    0.53 sec
          Start   13: shader_cache_native_paths
  13/8229 Test    #9: mingw_host_only_test_targets ..............................................................................................   Passed    1.48 sec
--
   1/8229 Test #3737: agc_driver_pm4_replay .....................................................................................................***Not Run   0.00 sec
          Start 3738: agc_driver_pm4_replay_tool
Failed test dependencies: agc_driver_pm4_replay
   2/8229 Test #3738: agc_driver_pm4_replay_tool ................................................................................................***Not Run   0.00 sec
          Start 1038: public_headers
   3/8229 Test #1038: public_headers ............................................................................................................   Passed   10.56 sec
          Start 4621: agc_shader_replay_requests
          Start 7645: guest_file_vector
          Start 3359: agc_driver_graphics
          Start 3347: agc_graphics_profile_draw
   4/8229 Test #4621: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start   43: progress_prs
   5/8229 Test   #43: progress_prs ..............................................................................................................   Passed   21.63 sec
3731/8229 Test #3738: agc_driver_pm4_replay_tool ................................................................................................***Not Run   0.00 sec
          Start 3739: agc_driver_precheck_memo_off
3732/8229 Test #3739: agc_driver_precheck_memo_off ..............................................................................................***Skipped   0.01 sec
          Start 3740: agc_driver_prepared_draw_plan_verify
3733/8229 Test #3740: agc_driver_prepared_draw_plan_verify ......................................................................................***Skipped   0.01 sec
          Start 3741: agc_driver_prepared_draw_retained_key
3734/8229 Test #3741: agc_driver_prepared_draw_retained_key .....................................................................................***Skipped   0.01 sec
          Start 3742: agc_driver_prepared_draw_content_key
3735/8229 Test #3742: agc_driver_prepared_draw_content_key ......................................................................................***Skipped   0.01 sec
          Start 3743: agc_driver_prepared_draw_late_key
3736/8229 Test #3743: agc_driver_prepared_draw_late_key .........................................................................................***Skipped   0.01 sec
          Start 3744: agc_driver_prepared_draw_late_key_untrimmed
3737/8229 Test #3744: agc_driver_prepared_draw_late_key_untrimmed ...............................................................................***Skipped   0.01 sec
          Start 3745: agc_driver_draw_cache_reuse_finisher_prepare
3738/8229 Test #3745: agc_driver_draw_cache_reuse_finisher_prepare ..............................................................................***Skipped   0.01 sec
          Start 3746: agc_driver_draw_cache_reuse_late_key
3739/8229 Test #3746: agc_driver_draw_cache_reuse_late_key ......................................................................................***Skipped   0.01 sec
          Start 3747: agc_driver_draw_cache_reuse_late_key_untrimmed
3740/8229 Test #3747: agc_driver_draw_cache_reuse_late_key_untrimmed ............................................................................***
```
