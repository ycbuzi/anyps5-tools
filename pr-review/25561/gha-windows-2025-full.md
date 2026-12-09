# #25561 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48303779119
head 202581ba71 merged into main 1e0df5eb2a as e84ba6cdc1; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 971s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8376; run 2: 99% tests passed, 1 tests failed out of 8376
failing on main too: guest_software_version_missing
new failures: windows_import_modules

## failure output
```
7657/8376 Test #7690: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 528 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 912
    #0 0x00007ffdd20a7be8 libc.prx+0x47be8
    #1 0x00007ffdd22ce779 libc.prx+0x26e779
    #2 0x00000000005ffa80
  stack return address candidates:
    [rsp+0x8] 0x00007ffdd20a7e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffdfe5a32d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007ffdfe5e19a9 ucrtbase.dll+0xc19a9
    [rsp+0xc8] 0x00007ffdfe5c4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff73b893495 guest_software_version_tests.exe+0x3495
    [rsp+0x1b8] 0x00007ffe00df5d26 ntdll.dll+0x15d26
    [rsp+0x278] 0x00007ffdfe5343a1 ucrtbase.dll+0x143a1
    [rsp+0x378] 0x00007ff73b89176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff73b891948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x00007ff73b8913ba guest_software_version_tests.exe+0x13ba
    [rsp+0x458] 0x00007ff73b891080 guest_software_version_tests.exe+0x1080
    [rsp+0x498] 0x00007ffdff2fdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x4c8] 0x00007ffe00e1f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 3344 '': rip 0x00007ffe00f45f04 ntdll.dll+0x165f04 rsp 0x0000000000a4fbd8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffe00e64945 ntdll.dll+0x84945
      0x00007ffdff2fdd37 KERNEL32.DLL+0x2dd37
--
   1/8376 Test #7690: guest_software_version_missing ............................................................................................   Passed    0.03 sec
          Start 7785: guest_file_vector_large_writes
   2/8376 Test #4716: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start   43: progress_prs
   3/8376 Test #3823: agc_driver_pm4_replay .....................................................................................................   Passed    0.33 sec
          Start 7786: guest_file_vector_large_limits
   4/8376 Test #8302: windows_import_modules ....................................................................................................***Failed    2.16 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_import_modules.py", line 1156, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_import_modules.py", line 1048, in main
    run_status = exit_code_with_preloaded_runtime(executable_path, preloaded_runtime)
8281/8376 Test #8302: windows_import_modules ....................................................................................................***Failed    1.80 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_import_modules.py", line 1156, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_import_modules.py", line 1048, in main
    run_status = exit_code_with_preloaded_runtime(executable_path, preloaded_runtime)
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_import_modules.py", line 381, in exit_code_with_preloaded_runtime
    assert loaded.value, (runtime_library, 'LoadLibraryA returned NULL in the suspended child')
           ^^^^^^^^^^^^
AssertionError: ('msvcrt.dll', 'LoadLibraryA returned NULL in the suspended child')

          Start 8312: patch_input_preservation_windows
8282/8376 Test #8311: patch_input_preservation_linux ............................................................................................   Passed    0.65 sec
          Start 8313: patch_input_preservation_controls
8283/8376 Test #8313: patch_input_preservation_controls .........................................................................................   Passed    0.16 sec
          Start 8314: output_collisions
8284/8376 Test #8312: patch_input_preservation_windows ..........................................................................................   Passed    0.61 sec
          Start 8315: secondary_output_collisions
8285/8376 Test #8310: input_preservation ........................................................................................................   Passed    2.35 sec
          Start 8316: dry_run_formats
8286/8376 Test #8316: dry_run_formats ...........................................................................................................   Passed    0.32 sec
          Start 8317: dry_run_modules
8287/8376 Test #8317: dry_run_modules ...........................................................................................................   Passed    0.45 sec
          Start 8318: dry_run_patches
8288/8376 Test #8315: secondary_output_collisions ...............................................................................................   Passed    2.10 sec
--
   4/8376 Test #8302: windows_import_modules ....................................................................................................***Failed    2.16 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_import_modules.py", line 1156, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_import_modules.py", line 1048, in main
    run_status = exit_code_with_preloaded_runtime(executable_path, preloaded_runtime)
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\t
```
