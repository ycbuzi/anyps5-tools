# #28466 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46521337137
head 138ffc1891 merged into main 76d0a4a7dc as b868f31386; runner win11-vs2026-arm64 20261123.225.2; WinLibs GCC 15.2.0
build rc 0 in 410s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests
failed in one of the two runs only (not counted): windows_runpath

## failure output
```
13/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   14.24 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpj6wmw8p_\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmph0f_jjyw\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpb1zzw3m_\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpixyoba1i\\indices.txt']' returned non-zero exit status 8.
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
  Cache size (GB): 0.0 / 2.0 ( 0.51%)
  Hits:            100 / 363 (27.55%)
  Misses:          263 / 363 (72.45%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpxak8j8v5/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.25 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.24 sec

100% tests passed, 0 tests failed out of 2

--
  13/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   12.82 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp4oc1qt4e\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpenl6jkrj\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpr081v7f4\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp_14j02sj\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         32 / 100 (32.00%)
    Preprocessed:   68 / 100 (68.00%)
1016/1172 Test #1017: call_zero_padding .........................................................................................................   Passed    0.26 sec
          Start 1020: linux_load_bounds
1017/1172 Test #1018: macos_tls_alu .............................................................................................................   Passed    0.35 sec
          Start 1021: linux_eh_frame_header
1018/1172 Test #1019: linux_load_alignment ......................................................................................................   Passed    0.35 sec
          Start 1022: linux_dynamic_strings
1019/1172 Test #1022: linux_dynamic_strings .....................................................................................................   Passed    0.50 sec
          Start 1023: guest_runpath
1020/1172 Test #1020: linux_load_bounds .........................................................................................................   Passed    2.13 sec
          Start 1024: executable_segments
1021/1172 Test #1023: guest_runpath .............................................................................................................   Passed    1.54 sec
          Start 1025: linux_executable_exports
1022/1172 Test #1021: linux_eh_frame_header .....................................................................................................   Passed    2.59 sec
          Start 1026: executable_tls_relocations
1023/1172 Test #1016: ignored_string_segments ...................................................................................................   Passed    4.02 sec
          Start 1027: executable_export_bounds
1024/1172 Test #1025: linux_executable_exports ..................................................................................................   Passed    2.40 sec
          Start 1028: executable_export_attributes
1025/1172 Test #1024: executable_segments .......................................................................................................   Passed    4.89 sec
          Start 1029: macos_empty_tls
1026/1172 Test #1028: executable_export_attributes ..............................................................................................   Passed    2.52 sec
          Start 1030: linux_entry_argv
1027/1172 Test #1029: macos_empty_tls ...........................................................................................................   Passed    0.29 sec
          Start 1031: linux_fixed_base
1028/1172 Test #1030: linux_entry_argv ..........................................................................................................   Passed    0.25 sec
          Start 1032: linux_main_stack_entry
--
 799/1172 Test #1017: call_zero_padding 
```
