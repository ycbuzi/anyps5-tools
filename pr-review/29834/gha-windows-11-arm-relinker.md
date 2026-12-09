# #29834 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48201281295
head 17a7356422 merged into main dfe37e03fd as 9ef2887acb; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 448s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_FixtureBuildTests select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_runpath windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: fma_double_lowering fma_lowering red_zone_framer_execution

## failure output
```
16/1268 Test   #12: build_changed_guest_tests .................................................................................................***Failed   20.89 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpygmzkty0\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp_5xcnmrl\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmphepcth6j\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmppt02aoil\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[2/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   382 / 382 (100.0%)
  Hits:            108 / 382 (28.27%)
    Direct:         33 / 108 (30.56%)
    Preprocessed:   75 / 108 (69.44%)
  Misses:          274 / 382 (71.73%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.55%)
  Hits:            108 / 382 (28.27%)
  Misses:          274 / 382 (71.73%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpdi0jgpwz/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.29 sec
2/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.35 sec

100% tests passed, 0 tests failed out of 2

--
  15/1268 Test   #12: build_changed_guest_tests .................................................................................................***Failed   11.91 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpwa_lzepf\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmps7lit8cm\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp3aeixs1l\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpvr8kvorc\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   382 / 382 (100.0%)
  Hits:            108 / 382 (28.27%)
    Direct:         33 / 108 (30.56%)
    Preprocessed:   75 / 108 (69.44%)
1106/1268 Test #1108: call_zero_padding .........................................................................................................   Passed    0.29 sec
          Start 1110: linux_load_alignment
1107/1268 Test #1104: tls_function_coverage_gs_traps_implicit ...................................................................................   Passed    0.66 sec
          Start 1111: linux_load_bounds
1108/1268 Test #1109: macos_tls_alu .............................................................................................................   Passed    0.41 sec
          Start 1112: linux_eh_frame_header
1109/1268 Test #1110: linux_load_alignment ......................................................................................................   Passed    0.44 sec
          Start 1113: linux_dynamic_strings
1110/1268 Test #1113: linux_dynamic_strings .....................................................................................................   Passed    0.63 sec
          Start 1114: guest_runpath
1111/1268 Test #1111: linux_load_bounds .........................................................................................................   Passed    2.58 sec
          Start 1115: executable_segments
1112/1268 Test #1114: guest_runpath .............................................................................................................   Passed    1.97 sec
          Start 1116: linux_executable_exports
1113/1268 Test #1112: linux_eh_frame_header .....................................................................................................   Passed    3.25 sec
          Start 1117: executable_tls_relocations
1114/1268 Test #1107: ignored_string_segments ...................................................................................................   Passed    5.02 sec
          Start 1118: executable_export_bounds
1115/1268 Test #1116: linux_executable_exports ..................................................................................................   Passed    2.94 sec
          Start 1119: executable_export_attributes
1116/1268 Test #1115: executable_segments .......................................................................................................   Passed    6.30 sec
          Start 1120: macos_empty_tls
1117/1268 Test #1119: executable_export_attributes ..............................................................................................   Passed    3.10 sec
          Start 1121: linux_entry_argv
1118/1268 Test #1120: macos_empty_tls ...................................................................................................
```
