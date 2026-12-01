# #17558 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46697286130
head 723ad905a2 merged into main 1891347284 as 8abb78b9a7; runner ubuntu24 20261122.23.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
70 of 1150 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 146s
build rc 0 in 15s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 1150; run 2: rerun of run 1 failures: 0% tests passed, 4 tests failed out of 4
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: conventions_git_errors tool_script_modes

## failure output
```
924/1150 Test  #922: amd64_only_converter ......................................................................................................***Exception: SegFault  0.63 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  928: linux_gnu_segments
 925/1150 Test  #926: windows_executable_exports ................................................................................................   Passed    0.13 sec
          Start  929: linux_tls_alignment
 926/1150 Test  #927: windows_fixed_base ........................................................................................................   Passed    0.17 sec
 927/1150 Test  #928: linux_gnu_segments ........................................................................................................   Passed    0.16 sec
          Start  930: elf_offsets
          Start  931: conversion_diagnostics
 928/1150 Test  #929: linux_tls_alignment .......................................................................................................   Passed    0.17 sec
          Start  932: dynamic_segment
 929/1150 Test  #930: elf_offsets ...............................................................................................................   Passed    0.17 sec
          Start  933: rela_size
 930/1150 Test  #931: conversion_diagnostics ....................................................................................................   Passed    0.21 sec
          Start  934: none_relocations
 931/1150 Test  #933: rela_size .................................................................................................................   Passed    0.28 sec
          Start  935: guest_none_relocations_plain_linux
 932/1150 Test  #932: dynamic_segment ...........................................................................................................   Passed    0.41 sec
          Start  936: guest_none_relocations_plain_windows
 933/1150 Test  #936: guest_none_relocations_plain_windows ......................................................................................   Passed    0.11 sec
          Start  937: guest_none_relocations_plain_macos
 934/1150 Test  #934: none_relocations ..........................................................................................................   Passed    0.44 sec
          Start  938: guest_none_relocations_plain_rejected
 935/1150 Test  #935: guest_none_relocations_plain_linux ........................................................................................   Passed    0.25 sec
          Start  939: guest_none_relocations_sce_linux
 224/1150 Test  #213: conventions_git_errors ....................................................................................................***Failed    3.59 sec
....F.
======================================================================
FAIL: test_top_level_python_shebangs_are_executable (__main__.ToolScriptModeTests.test_top_level_python_shebangs_are_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/tools/tests/test_check_conventions_git.py", line 180, in test_top_level_python_shebangs_are_executable
    self.assertEqual(mode, "100755", relative)
AssertionError: '100644' != '100755'
- 100644
+ 100755
 : tools/debug_nids.py

----------------------------------------------------------------------
Ran 6 tests in 3.473s

FAILED (failures=1)

          Start  228: test_registration_CheckRegistrationCliTests
 225/1150 Test  #228: test_registration_CheckRegistrationCliTests ...............................................................................   Passed    0.15 sec
          Start  229: test_registration_ScriptClassSelectionTests
 226/1150 Test  #225: test_registration_RegistrationJsonTests ...................................................................................   Passed    1.05 sec
          Start  230: unbuilt_exports
 227/1150 Test  #229: test_registration_ScriptClassSelectionTests ...............................................................................   Passed    0.27 sec
          Start  231: test_script_registration
 228/1150 Test  #219: conventions_unknown_nids ..................................................................................................   Passed    2.94 sec
 911/1150 Test  #907: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.55 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  915: symlink_file_writer_binary
 912/1150 Test  #914: param_json_utf8 ...........................................................................................................   Passed    0.35 sec
          Start  916: symlink_file_writer_text
 913/1150 Test  #915: symlink_file_writer_binary ................................................................................................   Passed    0.34 sec
          Start  917: file_writer_binary
 914/1150 Test  #916: symlink_file_writer_text ..................................................................................................   Passed    0.28 sec
          Start  918: file_writer_text
 915/1150 Test  #917: file_writer_binary ........................................................................................................   Passed    0.37 sec
          Start  919: linux_desktop_entry
 916/1150 Test  #919: linux_desktop_entry .......................................................................................................   Passed    0.09 sec
          Start  920: section_header_ranges
 917/1150 Test  #920: section_header_ranges .....................................................................................................   Passed    0.04 sec
          Start  921: linux_load_pages
 918/1150 Test  #918: file_writer_text .......................
```
