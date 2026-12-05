# #29043 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47459064110
head b3dbc5d861 merged into main 7eb6507907 as 778fd087bf; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 321s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 98% tests passed, 19 tests failed out of 1186
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests
failed in one of the two runs only (not counted): select_tests_SelectBuildTests

## failure output
```
13/1186 Test   #11: build_changed_guest_tests .................................................................................................***Failed   10.95 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpyfh1csem\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpe3o9im6i\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpfjz6_mqf\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpbayn_mi7\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         32 / 100 (32.00%)
    Preprocessed:   68 / 100 (68.00%)
  Misses:          263 / 363 (72.45%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.52%)
  Hits:            100 / 363 (27.55%)
  Misses:          263 / 363 (72.45%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpgsq6s2wh/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.17 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.18 sec

100% tests passed, 0 tests failed out of 2

--
   3/1186 Test   #11: build_changed_guest_tests .................................................................................................   Passed    9.58 sec
          Start  985: empty_tls
   4/1186 Test  #268: select_tests_SelectBuildTests .............................................................................................   Passed   10.21 sec
          Start  986: windows_tls_zero_fill
   5/1186 Test  #986: windows_tls_zero_fill .....................................................................................................***Failed    0.24 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-tls-zero-fill-n63iubae\\runnable.exe'

During handling of the above exception, another exception occurred:

1027/1186 Test #1028: call_zero_padding .........................................................................................................   Passed    0.22 sec
          Start 1031: linux_load_bounds
1028/1186 Test #1029: macos_tls_alu .............................................................................................................   Passed    0.29 sec
          Start 1032: linux_eh_frame_header
1029/1186 Test #1030: linux_load_alignment ......................................................................................................   Passed    0.29 sec
          Start 1033: linux_dynamic_strings
1030/1186 Test #1033: linux_dynamic_strings .....................................................................................................   Passed    0.45 sec
          Start 1034: guest_runpath
1031/1186 Test #1031: linux_load_bounds .........................................................................................................   Passed    1.78 sec
          Start 1035: executable_segments
1032/1186 Test #1034: guest_runpath .............................................................................................................   Passed    1.26 sec
          Start 1036: linux_executable_exports
1033/1186 Test #1032: linux_eh_frame_header .....................................................................................................   Passed    2.25 sec
          Start 1037: executable_tls_relocations
1034/1186 Test #1027: ignored_string_segments ...................................................................................................   Passed    3.28 sec
          Start 1038: executable_export_bounds
1035/1186 Test #1036: linux_executable_exports ..................................................................................................   Passed    1.94 sec
          Start 1039: executable_export_attributes
1036/1186 Test #1035: executable_segments .......................................................................................................   Passed    4.01 sec
          Start 1040: macos_empty_tls
1037/1186 Test #1040: macos_empty_tls ...........................................................................................................   Passed    0.23 sec
          Start 1041: linux_entry_argv
1038/1186 Test #1039: executable_export_attributes ..............................................................................................   Passed    2.16 sec
          Start 1042: linux_fixed_base
1039/1186 Test #1041: linux_entry_argv ..........................................................................................................   Passed    0.20 sec
          Start 1043: linux_main_stack_entry
--
 769/1186 Test #1028: call_zero_padding .........................................................................................................***Failed    0.21 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^
```
