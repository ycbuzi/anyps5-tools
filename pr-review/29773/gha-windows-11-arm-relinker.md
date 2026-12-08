# #29773 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48100649990
head 7247eb4f14 merged into main 19b85eb278 as db15168b39; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 50s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 98% tests passed, 22 tests failed out of 1268
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected fma_double_lowering fma_lowering guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_FixtureBuildTests select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: windows_sparse_load
failed in one of the two runs only (not counted): windows_runpath

## failure output
```
14/1268 Test   #12: build_changed_guest_tests .................................................................................................***Failed   16.02 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp8j8y_s0_\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpmhh72c7d\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpo0_sf4n1\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp3w5r0mv8\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   382 / 382 (100.0%)
  Hits:            377 / 382 (98.69%)
    Direct:        376 / 377 (99.73%)
    Preprocessed:    1 / 377 ( 0.27%)
  Misses:            5 / 382 ( 1.31%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.84%)
  Hits:            377 / 382 (98.69%)
  Misses:            5 / 382 ( 1.31%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmp1rdlzv2e/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.25 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.26 sec

100% tests passed, 0 tests failed out of 2

--
   5/1268 Test   #12: build_changed_guest_tests .................................................................................................   Passed   15.15 sec
          Start 1039: executable_module_imports_rejected
   6/1268 Test #1036: windows_executable_exports ................................................................................................***Failed    0.18 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_executable_exports.py", line 138, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_executable_exports.py", line 105, in main
    native_lookup(output)
    ~~~~~~~~~~~~~^^^^^^^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_windows_executable_exports.py", line 65, in native_lookup
    assert module, ctypes.get_last_error()
           ^^^^^^
1107/1268 Test #1108: call_zero_padding .........................................................................................................   Passed    0.28 sec
          Start 1111: linux_load_bounds
1108/1268 Test #1109: macos_tls_alu .............................................................................................................   Passed    0.47 sec
          Start 1112: linux_eh_frame_header
1109/1268 Test #1110: linux_load_alignment ......................................................................................................   Passed    0.45 sec
          Start 1113: linux_dynamic_strings
1110/1268 Test #1113: linux_dynamic_strings .....................................................................................................   Passed    0.63 sec
          Start 1114: guest_runpath
1111/1268 Test #1111: linux_load_bounds .........................................................................................................   Passed    2.74 sec
          Start 1115: executable_segments
1112/1268 Test #1114: guest_runpath .............................................................................................................   Passed    1.93 sec
          Start 1116: linux_executable_exports
1113/1268 Test #1112: linux_eh_frame_header .....................................................................................................   Passed    3.17 sec
          Start 1117: executable_tls_relocations
1114/1268 Test #1107: ignored_string_segments ...................................................................................................   Passed    4.93 sec
          Start 1118: executable_export_bounds
1115/1268 Test #1116: linux_executable_exports ..................................................................................................   Passed    2.82 sec
          Start 1119: executable_export_attributes
1116/1268 Test #1115: executable_segments .......................................................................................................   Passed    6.05 sec
          Start 1120: macos_empty_tls
1117/1268 Test #1119: executable_export_attributes ..............................................................................................   Passed    3.34 sec
          Start 1121: linux_entry_argv
1118/1268 Test #1120: macos_empty_tls ...........................................................................................................   Passed    0.37 sec
          Start 1122: linux_fixed_base
1119/1268 Test #1121: linux_entry_argv ..........................................................................................................   Passed    0.31 sec
          Start 1123: linux_main_stack_entry
--
 875/1268 Test #1108: call_zero_padding .........................................................................................................***Failed    0.26 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\
```
