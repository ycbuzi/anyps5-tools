# #29221 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47608624160
head 0611a90c49 merged into main d10e861ca2 as 2f89168208; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 314s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 98% tests passed, 20 tests failed out of 1204
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: windows_sparse_load

## failure output
```
13/1204 Test   #11: build_changed_guest_tests .................................................................................................***Failed    9.86 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpri8f7qt6\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpoi9uxrke\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpoic52vuy\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpe20lnqjw\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            106 / 374 (28.34%)
    Direct:         33 / 106 (31.13%)
    Preprocessed:   73 / 106 (68.87%)
  Misses:          268 / 374 (71.66%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.53%)
  Hits:            106 / 374 (28.34%)
  Misses:          268 / 374 (71.66%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpk0fjlspf/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.21 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.21 sec

100% tests passed, 0 tests failed out of 2

--
  18/1204 Test   #11: build_changed_guest_tests .................................................................................................   Passed    8.76 sec
          Start  956: red_zone_framer_execution
  19/1204 Test  #956: red_zone_framer_execution .................................................................................................   Passed   15.99 sec
          Start  184: conventions_function_bodies
  20/1204 Test  #247: rebase_verify_shard_1 .....................................................................................................   Passed   18.04 sec
          Start  246: rebase_verify
  21/1204 Test  #248: rebase_verify_shard_2 .....................................................................................................   Passed   20.24 sec
          Start   41: progress_prs
  22/1204 Test  #197: performance_bisect ........................................................................................................***Failed   28.66 sec
.......E...76c6d405647b sample 1: 60.00 FPS
76c6d405647b sample 2: 60.00 FPS
76c6d405647b sample 3: 60.00 FPS
76c6d405647b median: 60.00 FPS; spread 0.00%
1045/1204 Test #1046: call_zero_padding .........................................................................................................   Passed    0.23 sec
          Start 1049: linux_load_bounds
1046/1204 Test #1047: macos_tls_alu .............................................................................................................   Passed    0.25 sec
          Start 1050: linux_eh_frame_header
1047/1204 Test #1048: linux_load_alignment ......................................................................................................   Passed    0.26 sec
          Start 1051: linux_dynamic_strings
1048/1204 Test #1051: linux_dynamic_strings .....................................................................................................   Passed    0.38 sec
          Start 1052: guest_runpath
1049/1204 Test #1049: linux_load_bounds .........................................................................................................   Passed    1.73 sec
          Start 1053: executable_segments
1050/1204 Test #1052: guest_runpath .............................................................................................................   Passed    1.21 sec
          Start 1054: linux_executable_exports
1051/1204 Test #1050: linux_eh_frame_header .....................................................................................................   Passed    2.17 sec
          Start 1055: executable_tls_relocations
1052/1204 Test #1045: ignored_string_segments ...................................................................................................   Passed    3.23 sec
          Start 1056: executable_export_bounds
1053/1204 Test #1054: linux_executable_exports ..................................................................................................   Passed    1.84 sec
          Start 1057: executable_export_attributes
1054/1204 Test #1053: executable_segments .......................................................................................................   Passed    3.78 sec
          Start 1058: macos_empty_tls
1055/1204 Test #1058: macos_empty_tls ...........................................................................................................   Passed    0.27 sec
          Start 1059: linux_entry_argv
1056/1204 Test #1057: executable_export_attributes ..............................................................................................   Passed    2.20 sec
          Start 1060: linux_fixed_base
1057/1204 Test #1059: linux_entry_argv ..........................................................................................................   Passed    0.21 sec
          Start 1061: linux_main_stack_entry
--
 731/1204 Test #1046: call_zero_padding .........................................................................................................***Failed    0.17 sec
Tra
```
