# #28772 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47340809989
head 3346c9dd26 merged into main 484b0368d3 as c2525715e6; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 405s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: call_zero_padding empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_runpath windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: build_changed_guest_tests
failed in one of the two runs only (not counted): select_tests_FixtureBuildTests

## failure output
```
13/1182 Test   #11: build_changed_guest_tests .................................................................................................***Failed   17.08 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpyz5njlbv\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp8ro7_ide\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpblio7gh6\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpn84l6f88\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         31 / 100 (31.00%)
    Preprocessed:   69 / 100 (69.00%)
  Misses:          263 / 363 (72.45%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.51%)
  Hits:            100 / 363 (27.55%)
  Misses:          263 / 363 (72.45%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpuyfw8tvf/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.62 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.65 sec

100% tests passed, 0 tests failed out of 2

--
   3/1182 Test   #11: build_changed_guest_tests .................................................................................................***Failed   12.94 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpizdzy_3m\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp9_4lbqbg\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpyypbddiz\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmph63pwjom\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[2/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         31 / 100 (31.00%)
    Preprocessed:   69 / 100 (69.00%)
1023/1182 Test #1024: call_zero_padding .........................................................................................................   Passed    0.24 sec
          Start 1027: linux_load_bounds
1024/1182 Test #1025: macos_tls_alu .............................................................................................................   Passed    0.34 sec
          Start 1028: linux_eh_frame_header
1025/1182 Test #1026: linux_load_alignment ......................................................................................................   Passed    0.36 sec
          Start 1029: linux_dynamic_strings
1026/1182 Test #1029: linux_dynamic_strings .....................................................................................................   Passed    0.51 sec
          Start 1030: guest_runpath
1027/1182 Test #1027: linux_load_bounds .........................................................................................................   Passed    2.10 sec
          Start 1031: executable_segments
1028/1182 Test #1030: guest_runpath .............................................................................................................   Passed    1.54 sec
          Start 1032: linux_executable_exports
1029/1182 Test #1028: linux_eh_frame_header .....................................................................................................   Passed    2.60 sec
          Start 1033: executable_tls_relocations
1030/1182 Test #1023: ignored_string_segments ...................................................................................................   Passed    3.89 sec
          Start 1034: executable_export_bounds
1031/1182 Test #1032: linux_executable_exports ..................................................................................................   Passed    2.23 sec
          Start 1035: executable_export_attributes
1032/1182 Test #1031: executable_segments .......................................................................................................   Passed    4.68 sec
          Start 1036: macos_empty_tls
1033/1182 Test #1035: executable_export_attributes ..............................................................................................   Passed    2.50 sec
          Start 1037: linux_entry_argv
1034/1182 Test #1036: macos_empty_tls ...........................................................................................................   Passed    0.30 sec
          Start 1038: linux_fixed_base
1035/1182 Test #1037: linux_entry_argv ........................................................................................................
```
