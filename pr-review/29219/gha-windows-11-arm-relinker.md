# #29219 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47608624160
head 0aefcf10b6 merged into main d10e861ca2 as b6843c5622; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 421s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: windows_sparse_load
failed in one of the two runs only (not counted): windows_runpath

## failure output
```
13/1204 Test   #11: build_changed_guest_tests .................................................................................................***Failed   16.51 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp7q6m1qyb\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp4hymy4mu\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpar7dnpe5\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmplvkwnc56\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            106 / 374 (28.34%)
    Direct:         33 / 106 (31.13%)
    Preprocessed:   73 / 106 (68.87%)
  Misses:          268 / 374 (71.66%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.53%)
  Hits:            106 / 374 (28.34%)
  Misses:          268 / 374 (71.66%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmphsn1ww3v/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.23 sec
2/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.29 sec

100% tests passed, 0 tests failed out of 2

--
  13/1204 Test   #11: build_changed_guest_tests .................................................................................................***Failed   13.58 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpwd49vadb\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp7zaf3jsg\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp7pnuun1z\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp92hj2hoq\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            106 / 374 (28.34%)
    Direct:         33 / 106 (31.13%)
    Preprocessed:   73 / 106 (68.87%)
1044/1204 Test #1046: call_zero_padding .........................................................................................................   Passed    0.27 sec
          Start 1048: linux_load_alignment
1045/1204 Test #1042: tls_function_coverage_gs_traps_implicit ...................................................................................   Passed    0.63 sec
          Start 1049: linux_load_bounds
1046/1204 Test #1047: macos_tls_alu .............................................................................................................   Passed    0.41 sec
          Start 1050: linux_eh_frame_header
1047/1204 Test #1048: linux_load_alignment ......................................................................................................   Passed    0.38 sec
          Start 1051: linux_dynamic_strings
1048/1204 Test #1051: linux_dynamic_strings .....................................................................................................   Passed    0.59 sec
          Start 1052: guest_runpath
1049/1204 Test #1052: guest_runpath .............................................................................................................   Passed    1.78 sec
          Start 1053: executable_segments
1050/1204 Test #1049: linux_load_bounds .........................................................................................................   Passed    2.77 sec
          Start 1054: linux_executable_exports
1051/1204 Test #1050: linux_eh_frame_header .....................................................................................................   Passed    3.24 sec
          Start 1055: executable_tls_relocations
1052/1204 Test #1045: ignored_string_segments ...................................................................................................   Passed    4.69 sec
          Start 1056: executable_export_bounds
1053/1204 Test #1054: linux_executable_exports ..................................................................................................   Passed    2.75 sec
          Start 1057: executable_export_attributes
1054/1204 Test #1057: executable_export_attributes ..............................................................................................   Passed    3.09 sec
          Start 1058: macos_empty_tls
1055/1204 Test #1053: executable_segments .......................................................................................................   Passed    5.89 sec
          Start 1059: linux_entry_argv
1056/1204 Test #1058: macos_empty_tls .....................................................................................................
```
