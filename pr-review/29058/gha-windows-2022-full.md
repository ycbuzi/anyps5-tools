# #29058 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48164777941
head 9119dfcee3 merged into main dc51767e1b as 57bb297019; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 1 in 2492s, failed targets 1; run 1: 99% tests passed, 3 tests failed out of 8336; run 2: 99% tests passed, 1 tests failed out of 8336
failing on main too: guest_fios2 guest_software_version_missing
new failures: agc_guest_read_known_zero

## build errors
```
FAILED: [code=1] tests/agc_guest_read_known_zero_tests.exe 
C:\Windows\system32\cmd.exe /C "cd . && C:\winlibs\mingw64\bin\g++.exe -O3 -DNDEBUG -Wl,--wrap=main -Wl,--disable-high-entropy-va CMakeFiles/anyps5_windows_test_exit.dir/cmake/WindowsTestExit.cpp.obj CMakeFiles/anyps5_windows_test_manifest.dir/cmake/WindowsManifest.rc.obj core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/tests/GuestReadKnownZero.cpp.obj core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/GuestMemory.cpp.obj core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/PerformanceTraceThread.cpp.obj -o tests\agc_guest_read_known_zero_tests.exe -Wl,--out-implib,core\libs\prx\libSceAgcDriver\libagc_guest_read_known_zero_tests.dll.a -Wl,--major-image-version,0,--minor-image-version,0  core/libs/prx/libSceAgcDriver/libshader_recompiler_agc_driver.a  core/libs/libs/implib/liblibc.dll.a  3rdparty/glslang/SPIRV/libSPIRV.a  3rdparty/glslang/glslang/libglslang.a  -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32 && C:\Windows\system32\cmd.exe /C "cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceAgcDriver && C:\winlibs\mingw64\bin\cmake.exe -DDEST_DIR=D:/a/AnyPS5/AnyPS5/build/tests -P D:/a/AnyPS5/AnyPS5/cmake/CopyRuntimeFiles.cmake D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libc.prx D:/a/AnyPS5/AnyPS5/build/tests/agc_guest_read_known_zero_tests.exe && cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceAgcDriver && C:\winlibs\mingw64\bin\objcopy.exe --rename-section .eh_frame=.ehfram --rename-section .eh_fram=.ehfram D:/a/AnyPS5/AnyPS5/build/tests/agc_guest_read_known_zero_tests.exe""
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/GuestMemory.cpp.obj:GuestMemory.cpp:(.text+0x16762): undefined reference to `AgcDriver::ProfileOutput_nid_no_patch()'
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/GuestMemory.cpp.obj:GuestMemory.cpp:(.text+0x1690d): undefined reference to `AgcDriver::ProfileOutput_nid_no_patch()'
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/GuestMemory.cpp.obj:GuestMemory.cpp:(.text+0x17531): undefined reference to `AgcDriver::ProfileOutput_nid_no_patch()'
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/GuestMemory.cpp.obj:GuestMemory.cpp:(.text$_ZN9AgcDriver11GuestMemory11TimedAccessD1Ev[_ZN9AgcDriver11GuestMemory11TimedAccessD1Ev]+0x125): undefined reference to `AgcDriver::ProfileOutput_nid_no_patch()'
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/GuestMemory.cpp.obj:GuestMemory.cpp:(.text$_ZN9AgcDriver11GuestMemory11TimedAccessD1Ev[_ZN9AgcDriver11GuestMemory11TimedAccessD1Ev]+0x183): undefined reference to `AgcDriver::ProfileOutput_nid_no_patch()'
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceAgcDriver/CMakeFiles/agc_guest_read_known_zero_tests.dir/Execution/src/GuestMemory.cpp.obj:GuestMemory.cpp:(.text$_ZN9AgcDriver11GuestMemory11TimedAccessD1Ev[_ZN9AgcDriver11GuestMemory11TimedAccessD1Ev]+0x224): more undefined references to `AgcDriver::ProfileOutput_nid_no_patch()' follow
collect2.exe: error: ld returned 1 exit status
```

## failure output
```
4414/8336 Test #4424: agc_guest_read_known_zero .................................................................................................***Not Run   0.00 sec
          Start 4425: agc_handoff_spin
4415/8336 Test #4422: agc_guarded_memory_loads ..................................................................................................   Passed    0.21 sec
          Start 4426: agc_host_hdr
4416/8336 Test #4423: agc_guarded_memory_loads_coherent_atomic_loads ............................................................................   Passed    0.21 sec
          Start 4427: agc_host_import_retire
4417/8336 Test #4425: agc_handoff_spin ..........................................................................................................   Passed    0.17 sec
          Start 4428: agc_host_import_sparse
4418/8336 Test #4426: agc_host_hdr ..............................................................................................................   Passed    0.13 sec
          Start 4429: agc_host_import_retire_snapshot
4419/8336 Test #4427: agc_host_import_retire ....................................................................................................   Passed    0.21 sec
          Start 4430: agc_host_report
4420/8336 Test #4428: agc_host_import_sparse ....................................................................................................***Skipped   0.14 sec
          Start 4431: agc_host_report_vulkan
4421/8336 Test #4429: agc_host_import_retire_snapshot ...........................................................................................***Skipped   0.14 sec
          Start 4432: agc_image_memory
4422/8336 Test #4430: agc_host_report ...........................................................................................................   Passed    0.14 sec
          Start 4433: agc_image_memory_accounting
4423/8336 Test #4431: agc_host_report_vulkan ....................................................................................................   Passed    0.15 sec
          Start 4434: agc_image_memory_slabs_zero
4424/8336 Test #4432: agc_image_memory ..........................................................................................................   Passed    0.22 sec
          Start 4435: agc_image_memory_slabs_empty
4425/8336 Test #4398: frame_capture_minimize_shard_1 ............................................................................................   Passed    2.94 sec
          Start 4436: agc_indexed_indirect_patches
4426/8336 Test #4436: agc_indexed_indirect_patches ..............................................................................................   Passed    0.01 sec
          Start 4437: agc_integer_folding
--
   1/8336 Test #4424: agc_guest_read_known_zero .................................................................................................***Not Run   0.00 sec
          Start 5123: guest_fios2
          Start 7657: guest_software_version_missing
          Start 3798: agc_driver_pm4_replay
          Start 4690: agc_shader_replay_requests
   2/8336 Test #4690: agc_shader_replay_requests ................................................................................................   Passed    0.16 sec
          Start 7749: guest_file_vector
   3/8336 Test #7657: guest_software_version_missing ............................................................................................   Passed    0.19 sec
          Start 3400: agc_graphics_profile_draw
   4/8336 Test #3798: agc_driver_pm4_replay .....................................................................................................   Passed    0.45 sec
          Start 3412: agc_driver_graphics
   5/8336 Test #5123: guest_fios2 ...............................................................................................................   Passed    0.52 sec
          Start  948: frame_replay_compare
5108/8336 Test #5123: guest_fios2 ...............................................................................................................Exit code 0xc0000409***Exception:   0.32 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 490 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) 6973P-C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1139 RunThread] RunThread entry=0x7ffb0b819de0 arg=0000000000000000 self=00000002000001e0
guest_fios2 check failed at line 800
FATAL: abort() (SIGABRT) on thread 2116
    #0 0x00007ffb08d24328 libc.prx+0x44328
  stack return address candidates:
    [rsp+0x8] 0x00007ffb08d245b2 libc.prx+0x445b2
    [rsp+0x18] 0x00007ffb2d7eb82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffb2d7ebb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffb2d7ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff6697b1e09 guest_fios2_tests.exe+0x1e09
    [rsp+0x128] 0x00007ff6697cf4d7 guest_fios2_tests.exe+0x1f4d7
    [rsp+0x148] 0x00007ffb2fd34dc9 ntdll.dll+0x14dc9
    [rsp+0x238] 0x00007ffb2fd49fe1 ntdll.dll+0x29fe1
    [rsp+0x2d8] 0x00007ffb2fd54acd ntdll.dll+0x34acd
    [rsp+0x348] 0x00007ff6697b2400 guest_fios2_tests.exe+0x2400
    [rsp+0x378] 0x00007ff6697b3a30 guest_fios2_tests.exe+0x3a30
    [rsp+0x3a8] 0x00007ff6697b38b0 guest_fios2_tests.exe+0x38b0
    [rsp+0x428] 0x00007ffb2fd54c01 ntdll.dll+0x34c01
    [rsp+0x698] 0x00007ff6697b176b guest_fios2_tests.exe+0x176b
    [rsp+0x6a8] 0x00007ff6697c0ce8 guest_fios2_tests.exe+0x10ce8
    [rsp+0x6d8] 0x00007ff6697b13ba guest_fios2_tests.exe+0x13ba
    [rsp+0x778] 0x00007ff6697b1080 guest_fios2_tests.exe+0x1080
    [rsp+0x7b8] 0x00007ffb2e604f80 KERNEL32.DLL+0x14f80
--
   5/8336 Test #5123: guest_fios2 .....................................................................
```
