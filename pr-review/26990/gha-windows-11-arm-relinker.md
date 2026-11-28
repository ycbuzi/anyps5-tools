# #26990 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head b3c149b6f2 merged into main 21940f44a5 as 1c682d81db; runner win11-vs2026-arm64 20261115.219.1; WinLibs GCC 15.2.0
build rc 0 in 41s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 5; run 2: 100% tests passed, 0 tests failed out of 5
failing on main too: build_changed_guest_tests call_zero_padding empty_tls guest_module_dir guest_tls select_tests_FixtureBuildTests windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: test_script_registration
failed in one of the two runs only (not counted): select_tests_SelectBuildTests weak_imports

## failure output
```
12/1144 Test   #11: build_changed_guest_tests .................................................................................................***Failed   10.41 sec
............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmppvpjk3xs\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpb8oxlc_z\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp5dtjj1tr\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpvhcg4o7h\\indices.txt']' returned non-zero exit status 8.
...ninja: no work to do.
[1/2] Building C object CMakeFiles/producer.dir/marker.c.obj
[2/2] Linking C executable producer.exe
[1/8] Building C object CMakeFiles/validator.dir/marker.c.obj
[2/8] Building C object CMakeFiles/aux_producer.dir/marker.c.obj
[3/8] Building C object CMakeFiles/verifier.dir/marker.c.obj
[4/8] Building C object CMakeFiles/cleaner.dir/marker.c.obj
[5/8] Linking C executable aux_producer.exe
[6/8] Linking C executable validator.exe
[7/8] Linking C executable verifier.exe
[8/8] Linking C executable cleaner.exe
Cacheable calls:   360 / 360 (100.0%)
  Hits:            358 / 360 (99.44%)
    Direct:        358 / 358 (100.0%)
    Preprocessed:    0 / 358 ( 0.00%)
  Misses:            2 / 360 ( 0.56%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.52%)
  Hits:            358 / 360 (99.44%)
  Misses:            2 / 360 ( 0.56%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpsnt18d7x/build
    Start 1: produce
--
  12/1144 Test   #11: build_changed_guest_tests .................................................................................................***Failed    8.67 sec
............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpfl25flni\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpejs0bqj9\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpcz8crcj8\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmptjwkgxv4\\indices.txt']' returned non-zero exit status 8.
...ninja: no work to do.
[1/2] Building C object CMakeFiles/producer.dir/marker.c.obj
[2/2] Linking C executable producer.exe
[1/8] Building C object CMakeFiles/aux_producer.dir/marker.c.obj
[2/8] Building C object CMakeFiles/verifier.dir/marker.c.obj
[3/8] Building C object CMakeFiles/validator.dir/marker.c.obj
[4/8] Building C object CMakeFiles/cleaner.dir/marker.c.obj
[5/8] Linking C executable aux_producer.exe
[6/8] Linking C executable validator.exe
 994/1144 Test  #995: call_zero_padding .........................................................................................................   Passed    0.26 sec
          Start  998: linux_load_bounds
 995/1144 Test  #996: macos_tls_alu .............................................................................................................   Passed    0.32 sec
          Start  999: linux_eh_frame_header
 996/1144 Test  #997: linux_load_alignment ......................................................................................................   Passed    0.31 sec
          Start 1000: linux_dynamic_strings
 997/1144 Test #1000: linux_dynamic_strings .....................................................................................................   Passed    0.46 sec
          Start 1001: guest_runpath
 998/1144 Test  #998: linux_load_bounds .........................................................................................................   Passed    1.87 sec
          Start 1002: executable_segments
 999/1144 Test #1001: guest_runpath .............................................................................................................   Passed    1.44 sec
          Start 1003: linux_executable_exports
1000/1144 Test  #999: linux_eh_frame_header .....................................................................................................   Passed    2.40 sec
          Start 1004: executable_tls_relocations
1001/1144 Test  #994: ignored_string_segments ...................................................................................................   Passed    3.44 sec
          Start 1005: executable_export_bounds
1002/1144 Test #1003: linux_executable_exports ..................................................................................................   Passed    2.03 sec
          Start 1006: executable_export_attributes
1003/1144 Test #1002: executable_segments .......................................................................................................   Passed    4.36 sec
          Start 1007: macos_empty_tls
1004/1144 Test #1007: macos_empty_tls ...........................................................................................................   Passed    0.25 sec
          Start 1008: linux_entry_argv
1005/1144 Test #1006: executable_export_attributes ..............................................................................................   Passed    2.38 sec
          Start 1009: linux_fixed_base
1006/1144 Test #1008: linux_entry_argv ..........................................................................................................   Passed    0.23 sec
          Start 1010: l
```
