# #27013 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45549817725
head 34e37c7e6e merged into main a39b73ebe0 as 2062817f82; runner win11-vs2026-arm64 20261115.219.1; WinLibs GCC 15.2.0
build rc 0 in 39s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 5; run 2: 100% tests passed, 0 tests failed out of 5
failing on main too: build_changed_guest_tests call_zero_padding empty_tls guest_module_dir guest_tls select_tests_SelectBuildTests windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests

## failure output
```
12/1145 Test   #11: build_changed_guest_tests .................................................................................................***Failed    9.64 sec
............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp8rvth001\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpk457a3ek\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmps6zuu3hr\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpmewvjlkd\\indices.txt']' returned non-zero exit status 8.
...ninja: no work to do.
[1/2] Building C object CMakeFiles/producer.dir/marker.c.obj
[2/2] Linking C executable producer.exe
[1/8] Building C object CMakeFiles/validator.dir/marker.c.obj
[2/8] Building C object CMakeFiles/verifier.dir/marker.c.obj
[3/8] Building C object CMakeFiles/aux_producer.dir/marker.c.obj
[4/8] Building C object CMakeFiles/cleaner.dir/marker.c.obj
[5/8] Linking C executable validator.exe
[6/8] Linking C executable aux_producer.exe
[7/8] Linking C executable verifier.exe
[8/8] Linking C executable cleaner.exe
Cacheable calls:   360 / 360 (100.0%)
  Hits:            359 / 360 (99.72%)
    Direct:        359 / 359 (100.0%)
    Preprocessed:    0 / 359 ( 0.00%)
  Misses:            1 / 360 ( 0.28%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.53%)
  Hits:            359 / 360 (99.72%)
  Misses:            1 / 360 ( 0.28%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmp9s2gn7sn/build
    Start 1: produce
--
  10/1145 Test   #11: build_changed_guest_tests .................................................................................................***Failed    8.74 sec
............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpxxlio1hv\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpq5kydwak\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpj_m8mtcg\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpx5dza3_i\\indices.txt']' returned non-zero exit status 8.
...ninja: no work to do.
[1/2] Building C object CMakeFiles/producer.dir/marker.c.obj
[2/2] Linking C executable producer.exe
[1/8] Building C object CMakeFiles/aux_producer.dir/marker.c.obj
[2/8] Building C object CMakeFiles/validator.dir/marker.c.obj
[3/8] Building C object CMakeFiles/verifier.dir/marker.c.obj
[4/8] Building C object CMakeFiles/cleaner.dir/marker.c.obj
[5/8] Linking C executable aux_producer.exe
[6/8] Linking C executable verifier.exe
 995/1145 Test  #996: call_zero_padding .........................................................................................................   Passed    0.22 sec
          Start  999: linux_load_bounds
 996/1145 Test  #997: macos_tls_alu .............................................................................................................   Passed    0.30 sec
          Start 1000: linux_eh_frame_header
 997/1145 Test  #998: linux_load_alignment ......................................................................................................   Passed    0.30 sec
          Start 1001: linux_dynamic_strings
 998/1145 Test #1001: linux_dynamic_strings .....................................................................................................   Passed    0.44 sec
          Start 1002: guest_runpath
 999/1145 Test  #999: linux_load_bounds .........................................................................................................   Passed    1.84 sec
          Start 1003: executable_segments
1000/1145 Test #1002: guest_runpath .............................................................................................................   Passed    1.37 sec
          Start 1004: linux_executable_exports
1001/1145 Test #1000: linux_eh_frame_header .....................................................................................................   Passed    2.31 sec
          Start 1005: executable_tls_relocations
1002/1145 Test  #995: ignored_string_segments ...................................................................................................   Passed    3.36 sec
          Start 1006: executable_export_bounds
1003/1145 Test #1004: linux_executable_exports ..................................................................................................   Passed    1.81 sec
          Start 1007: executable_export_attributes
1004/1145 Test #1003: executable_segments .......................................................................................................   Passed    4.19 sec
          Start 1008: macos_empty_tls
1005/1145 Test #1007: executable_export_attributes ..............................................................................................   Passed    2.30 sec
          Start 1009: linux_entry_argv
1006/1145 Test #1008: macos_empty_tls ...........................................................................................................   Passed    0.29 sec
          Start 1010: linux_fixed_base
1007/1145 Test #1009: linux_entry_argv ..........................................................................................................   Passed    0.31 sec
          Start 1011: li
```
