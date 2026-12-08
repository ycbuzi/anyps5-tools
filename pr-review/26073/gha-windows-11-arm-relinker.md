# #26073 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47984389171
head 57dfd19ce0 merged into main 1a62cd6a87 as 4e3b06aced; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 31s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: none
new failures: build_changed_guest_tests empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
failed in one of the two runs only (not counted): call_zero_padding select_tests_FixtureBuildTests select_tests_SelectBuildTests windows_bss windows_runpath

## failure output
```
14/1239 Test   #12: build_changed_guest_tests .................................................................................................***Failed   11.31 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp781n6c53\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp08ukudo_\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpxe81ollb\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpxo8biocn\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            373 / 374 (99.73%)
    Direct:        373 / 373 (100.0%)
    Preprocessed:    0 / 373 ( 0.00%)
  Misses:            1 / 374 ( 0.27%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.54%)
  Hits:            373 / 374 (99.73%)
  Misses:            1 / 374 ( 0.27%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpgrw3s89z/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.17 sec
2/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.33 sec

100% tests passed, 0 tests failed out of 2

--
   4/1239 Test   #12: build_changed_guest_tests .................................................................................................***Failed   11.00 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpgfupb2ot\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmptvk9w9bk\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmppgdeooj1\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpitaupfl0\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            373 / 374 (99.73%)
    Direct:        373 / 373 (100.0%)
    Preprocessed:    0 / 373 ( 0.00%)
1078/1239 Test #1079: call_zero_padding .........................................................................................................   Passed    0.21 sec
          Start 1082: linux_load_bounds
1079/1239 Test #1080: macos_tls_alu .............................................................................................................   Passed    0.30 sec
          Start 1083: linux_eh_frame_header
1080/1239 Test #1081: linux_load_alignment ......................................................................................................   Passed    0.29 sec
          Start 1084: linux_dynamic_strings
1081/1239 Test #1084: linux_dynamic_strings .....................................................................................................   Passed    0.43 sec
          Start 1085: guest_runpath
1082/1239 Test #1082: linux_load_bounds .........................................................................................................   Passed    1.91 sec
          Start 1086: executable_segments
1083/1239 Test #1085: guest_runpath .............................................................................................................   Passed    1.33 sec
          Start 1087: linux_executable_exports
1084/1239 Test #1083: linux_eh_frame_header .....................................................................................................   Passed    2.26 sec
          Start 1088: executable_tls_relocations
1085/1239 Test #1078: ignored_string_segments ...................................................................................................   Passed    3.48 sec
          Start 1089: executable_export_bounds
1086/1239 Test #1087: linux_executable_exports ..................................................................................................   Passed    2.08 sec
          Start 1090: executable_export_attributes
1087/1239 Test #1086: executable_segments .......................................................................................................   Passed    4.29 sec
          Start 1091: macos_empty_tls
1088/1239 Test #1090: executable_export_attributes ..............................................................................................   Passed    2.38 sec
1089/1239 Test #1091: macos_empty_tls ...........................................................................................................   Passed    0.22 sec
          Start 1092: linux_entry_argv
          Start 1093: linux_fixed_base
1090/1239 Test #1092: linux_entry_argv ......................................................................................................
```
