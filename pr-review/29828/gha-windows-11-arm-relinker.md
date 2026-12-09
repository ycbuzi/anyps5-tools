# #29828 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48267837571
head 3e5204ba35 merged into main 570abbae80 as 7587cdb8c7; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 31s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests

## failure output
```
13/1277 Test   #12: build_changed_guest_tests .................................................................................................***Failed   11.35 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpwbu5k7qa\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp2n0ji711\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp_nj8tu9z\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpl_q8u_g8\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   382 / 382 (100.0%)
  Hits:            381 / 382 (99.74%)
    Direct:        381 / 381 (100.0%)
    Preprocessed:    0 / 381 ( 0.00%)
  Misses:            1 / 382 ( 0.26%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.56%)
  Hits:            381 / 382 (99.74%)
  Misses:            1 / 382 ( 0.26%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpf8tb0i5b/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.38 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.39 sec

100% tests passed, 0 tests failed out of 2

--
  14/1277 Test   #12: build_changed_guest_tests .................................................................................................***Failed   11.54 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp8_q0hspo\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp6y5x0je3\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpgttzl0zl\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpystjf8n8\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[2/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   382 / 382 (100.0%)
  Hits:            381 / 382 (99.74%)
    Direct:        381 / 381 (100.0%)
    Preprocessed:    0 / 381 ( 0.00%)
1115/1277 Test #1117: call_zero_padding .........................................................................................................   Passed    0.20 sec
          Start 1119: linux_load_alignment
1116/1277 Test #1113: tls_function_coverage_gs_traps_implicit ...................................................................................   Passed    0.48 sec
          Start 1120: linux_load_bounds
1117/1277 Test #1118: macos_tls_alu .............................................................................................................   Passed    0.30 sec
          Start 1121: linux_eh_frame_header
1118/1277 Test #1119: linux_load_alignment ......................................................................................................   Passed    0.34 sec
          Start 1122: linux_dynamic_strings
1119/1277 Test #1122: linux_dynamic_strings .....................................................................................................   Passed    0.47 sec
          Start 1123: guest_runpath
1120/1277 Test #1120: linux_load_bounds .........................................................................................................   Passed    1.97 sec
          Start 1124: executable_segments
1121/1277 Test #1123: guest_runpath .............................................................................................................   Passed    1.33 sec
          Start 1125: linux_executable_exports
1122/1277 Test #1121: linux_eh_frame_header .....................................................................................................   Passed    2.35 sec
          Start 1126: executable_tls_relocations
1123/1277 Test #1116: ignored_string_segments ...................................................................................................   Passed    3.48 sec
          Start 1127: executable_export_bounds
1124/1277 Test #1125: linux_executable_exports ..................................................................................................   Passed    2.09 sec
          Start 1128: executable_export_attributes
1125/1277 Test #1124: executable_segments .......................................................................................................   Passed    4.41 sec
          Start 1129: macos_empty_tls
1126/1277 Test #1128: executable_export_attributes ..............................................................................................   Passed    2.31 sec
          Start 1130: linux_entry_argv
1127/1277 Test #1129: macos_empty_tls ...................................................................................................
```
