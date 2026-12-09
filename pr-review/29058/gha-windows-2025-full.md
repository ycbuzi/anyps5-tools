# #29058 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48164777941
head 9119dfcee3 merged into main dc51767e1b as 28c13dbbb0; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 1 in 2963s, failed targets 1; run 1: 99% tests passed, 2 tests failed out of 8336; run 2: 99% tests passed, 1 tests failed out of 8336
failing on main too: guest_software_version_missing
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
4415/8336 Test #4422: agc_guarded_memory_loads ..................................................................................................   Passed    0.12 sec
          Start 4426: agc_host_hdr
4416/8336 Test #4423: agc_guarded_memory_loads_coherent_atomic_loads ............................................................................   Passed    0.11 sec
          Start 4427: agc_host_import_retire
4417/8336 Test #4426: agc_host_hdr ..............................................................................................................   Passed    0.04 sec
          Start 4428: agc_host_import_sparse
4418/8336 Test #4425: agc_handoff_spin ..........................................................................................................   Passed    0.09 sec
          Start 4429: agc_host_import_retire_snapshot
4419/8336 Test #4428: agc_host_import_sparse ....................................................................................................***Skipped   0.02 sec
          Start 4430: agc_host_report
4420/8336 Test #4429: agc_host_import_retire_snapshot ...........................................................................................***Skipped   0.02 sec
          Start 4431: agc_host_report_vulkan
4421/8336 Test #4427: agc_host_import_retire ....................................................................................................   Passed    0.08 sec
          Start 4432: agc_image_memory
4422/8336 Test #4430: agc_host_report ...........................................................................................................   Passed    0.03 sec
          Start 4433: agc_image_memory_accounting
4423/8336 Test #4431: agc_host_report_vulkan ....................................................................................................   Passed    0.03 sec
          Start 4434: agc_image_memory_slabs_zero
4424/8336 Test #4434: agc_image_memory_slabs_zero ...............................................................................................   Passed    0.04 sec
          Start 4435: agc_image_memory_slabs_empty
4425/8336 Test #4433: agc_image_memory_accounting ...............................................................................................   Passed    0.05 sec
          Start 4436: agc_indexed_indirect_patches
4426/8336 Test #4432: agc_image_memory ..........................................................................................................   Passed    0.08 sec
          Start 4437: agc_integer_folding
--
   1/8336 Test #4424: agc_guest_read_known_zero .................................................................................................***Not Run   0.00 sec
          Start 7657: guest_software_version_missing
          Start 3798: agc_driver_pm4_replay
          Start 4690: agc_shader_replay_requests
          Start 7749: guest_file_vector
   2/8336 Test #7657: guest_software_version_missing ............................................................................................   Passed    0.03 sec
          Start 3400: agc_graphics_profile_draw
   3/8336 Test #4690: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start 3412: agc_driver_graphics
   4/8336 Test #3798: agc_driver_pm4_replay .....................................................................................................   Passed    0.30 sec
          Start   43: progress_prs
   5/8336 Test   #43: progress_prs ..............................................................................................................   Passed   18.26 sec
          Start  202: performance_bisect
7624/8336 Test #7657: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 530 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 8748
    #0 0x00007ffaea494328 libc.prx+0x44328
    #1 0x00007ffaea6b9639 libc.prx+0x269639
    #2 0x0000000000bff890
  stack return address candidates:
    [rsp+0x8] 0x00007ffaea4945b2 libc.prx+0x445b2
    [rsp+0x18] 0x00007ffb165a32d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007ffb165e19a9 ucrtbase.dll+0xc19a9
    [rsp+0xc8] 0x00007ffb165c4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff6f3ea3495 guest_software_version_tests.exe+0x3495
    [rsp+0x1b8] 0x00007ffb19435d26 ntdll.dll+0x15d26
    [rsp+0x278] 0x00007ffb165343a1 ucrtbase.dll+0x143a1
    [rsp+0x378] 0x00007ff6f3ea176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff6f3ea1948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x00007ff6f3ea13ba guest_software_version_tests.exe+0x13ba
    [rsp+0x458] 0x00007ff6f3ea1080 guest_software_version_tests.exe+0x1080
    [rsp+0x498] 0x00007ffb183cdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x4c8] 0x00007ffb1945f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 7824 '': rip 0x00007ffb19585f04 ntdll.dll+0x165f04 rsp 0x000000000104f9a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb194a4945 ntdll.dll+0x84945
      0x00007ffb183cdd37 KERNEL32.DLL+0x2dd37
--
   2/8336 Test #7657: guest_software_version_missing ............................................................................................   Passed    0.03 sec
   
```
