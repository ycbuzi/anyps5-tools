# #28351 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47044198129
head f1fcf34a64 merged into main cde48b5800 as 33b36410ef; runner win11-vs2026-arm64 20261123.225.2; WinLibs GCC 15.2.0
build rc 0 in 405s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: call_zero_padding empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_FixtureBuildTests select_tests_SelectBuildTests weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: build_changed_guest_tests
failed in one of the two runs only (not counted): windows_bss windows_runpath

## failure output
```
13/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   14.16 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmppp02ch4k\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmppnpc92ee\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp6xaqcf12\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpv8fvv3q2\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         32 / 100 (32.00%)
    Preprocessed:   68 / 100 (68.00%)
  Misses:          263 / 363 (72.45%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.51%)
  Hits:            100 / 363 (27.55%)
  Misses:          263 / 363 (72.45%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmplgher6vj/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.25 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.27 sec

100% tests passed, 0 tests failed out of 2

--
   3/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   12.32 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp5ntkmxnm\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpcqybly1f\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmppaspyi_3\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpoe0u8gge\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         32 / 100 (32.00%)
    Preprocessed:   68 / 100 (68.00%)
1016/1172 Test #1017: call_zero_padding .........................................................................................................   Passed    0.25 sec
          Start 1020: linux_load_bounds
1017/1172 Test #1018: macos_tls_alu .............................................................................................................   Passed    0.34 sec
          Start 1021: linux_eh_frame_header
1018/1172 Test #1019: linux_load_alignment ......................................................................................................   Passed    0.36 sec
          Start 1022: linux_dynamic_strings
1019/1172 Test #1022: linux_dynamic_strings .....................................................................................................   Passed    0.51 sec
          Start 1023: guest_runpath
1020/1172 Test #1020: linux_load_bounds .........................................................................................................   Passed    2.05 sec
          Start 1024: executable_segments
1021/1172 Test #1023: guest_runpath .............................................................................................................   Passed    1.51 sec
          Start 1025: linux_executable_exports
1022/1172 Test #1021: linux_eh_frame_header .....................................................................................................   Passed    2.52 sec
          Start 1026: executable_tls_relocations
1023/1172 Test #1016: ignored_string_segments ...................................................................................................   Passed    3.90 sec
          Start 1027: executable_export_bounds
1024/1172 Test #1025: linux_executable_exports ..................................................................................................   Passed    2.26 sec
          Start 1028: executable_export_attributes
1025/1172 Test #1024: executable_segments .......................................................................................................   Passed    4.65 sec
          Start 1029: macos_empty_tls
1026/1172 Test #1029: macos_empty_tls ...........................................................................................................   Passed    0.28 sec
          Start 1030: linux_entry_argv
1027/1172 Test #1028: executable_export_attributes ..............................................................................................   Passed    2.52 sec
          Start 1031: linux_fixed_base
1028/1172 Test #1030: linux_entry_argv ........................................................................................................
```
