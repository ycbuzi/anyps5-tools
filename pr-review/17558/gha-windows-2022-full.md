# #17558 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46697286130
head 723ad905a2 merged into main 1891347284 as b3b540ba37; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 568s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7501; run 2: 99% tests passed, 4 tests failed out of 7501
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: conventions_git_errors tool_script_modes

## failure output
```
222/7501 Test  #213: conventions_git_errors ....................................................................................................***Failed   13.41 sec
....F.
======================================================================
FAIL: test_top_level_python_shebangs_are_executable (__main__.ToolScriptModeTests.test_top_level_python_shebangs_are_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_check_conventions_git.py", line 180, in test_top_level_python_shebangs_are_executable
    self.assertEqual(mode, "100755", relative)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: '100644' != '100755'
- 100644
+ 100755
 : tools/debug_nids.py

----------------------------------------------------------------------
Ran 6 tests in 13.217s

FAILED (failures=1)

          Start  223: conventions_helpers
 223/7501 Test  #222: conventions_debt_labels ...................................................................................................   Passed    0.92 sec
          Start  224: test_registration
 224/7501 Test  #223: conventions_helpers .......................................................................................................   Passed    0.21 sec
          Start  225: test_registration_RegistrationJsonTests
 225/7501 Test  #224: test_registration .........................................................................................................   Passed    1.10 sec
          Start  226: test_registration_ScriptRegistrationTests
--
   6/7501 Test  #213: conventions_git_errors ....................................................................................................***Failed   14.08 sec
....F.
======================================================================
FAIL: test_top_level_python_shebangs_are_executable (__main__.ToolScriptModeTests.test_top_level_python_shebangs_are_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_check_conventions_git.py", line 180, in test_top_level_python_shebangs_are_executable
    self.assertEqual(mode, "100755", relative)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: '100644' != '100755'
- 100644
+ 100755
 : tools/debug_nids.py
 458/7501 Test  #458: tool_script_modes .........................................................................................................***Failed    0.20 sec
F
======================================================================
FAIL: test_a_tool_with_a_shebang_is_executable (__main__.ToolScriptModeTests.test_a_tool_with_a_shebang_is_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_tool_script_modes.py", line 28, in test_a_tool_with_a_shebang_is_executable
    self.assertEqual(problems, [])
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
AssertionError: Lists differ: ['tools/debug_nids.py has a shebang but mode 100644'] != []

First list contains 1 additional elements.
First extra element 0:
'tools/debug_nids.py has a shebang but mode 100644'

- ['tools/debug_nids.py has a shebang but mode 100644']
+ []

----------------------------------------------------------------------
Ran 1 test in 0.050s

FAILED (failures=1)

          Start  459: env_reference
 459/7501 Test  #459: env_reference .............................................................................................................   Passed    0.50 sec
          Start  460: conventions_env_reference_test_a_check_from_a_subdirectory_reports_the_same_findings
--
   1/7501 Test  #458: tool_script_modes .........................................................................................................***Failed    0.20 sec
F
======================================================================
FAIL: test_a_tool_with_a_shebang_is_executable (__main__.ToolScriptModeTests.test_a_tool_with_a_shebang_is_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_tool_script_modes.py", line 28, in test_a_tool_with_a_shebang_is_executable
    self.assertEqual(problems, [])
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^
AssertionError: Lists differ: ['tools/debug_nids.py has a shebang but mode 100644'] != []

First list contains 1 additional elements.
First extra element 0:
6364/7501 Test #6382: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 6636
    #0 0x00007ffd894c1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffd894c2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffdaf8a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffdafdabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffdafdacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff68fde182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff68fdede7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffdb211bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffdb2152500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff68fde176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff
```
