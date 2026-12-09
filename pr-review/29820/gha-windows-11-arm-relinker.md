# #29820 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48267837571
head f7b731b2f9 merged into main 570abbae80 as 208f787a8a; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 42s, failed targets 0; run 1: 98% tests passed, 23 tests failed out of 1277; run 2: 98% tests passed, 23 tests failed out of 1277
failing on main too: call_zero_padding empty_tls executable_module_imports_rejected fma_double_lowering fma_lowering guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_runpath windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests

## failure output
```
1116/1277 Test #1117: call_zero_padding .........................................................................................................   Passed    0.35 sec
          Start 1120: linux_load_bounds
1117/1277 Test #1119: linux_load_alignment ......................................................................................................   Passed    0.41 sec
          Start 1121: linux_eh_frame_header
1118/1277 Test #1118: macos_tls_alu .............................................................................................................   Passed    0.48 sec
          Start 1122: linux_dynamic_strings
1119/1277 Test #1122: linux_dynamic_strings .....................................................................................................   Passed    0.67 sec
          Start 1123: guest_runpath
1120/1277 Test #1120: linux_load_bounds .........................................................................................................   Passed    2.72 sec
          Start 1124: executable_segments
1121/1277 Test #1123: guest_runpath .............................................................................................................   Passed    1.92 sec
          Start 1125: linux_executable_exports
1122/1277 Test #1121: linux_eh_frame_header .....................................................................................................   Passed    3.24 sec
          Start 1126: executable_tls_relocations
1123/1277 Test #1116: ignored_string_segments ...................................................................................................   Passed    5.02 sec
          Start 1127: executable_export_bounds
1124/1277 Test #1125: linux_executable_exports ..................................................................................................   Passed    2.87 sec
          Start 1128: executable_export_attributes
1125/1277 Test #1124: executable_segments .......................................................................................................   Passed    5.96 sec
          Start 1129: macos_empty_tls
1126/1277 Test #1128: executable_export_attributes ..............................................................................................   Passed    3.24 sec
          Start 1130: linux_entry_argv
1127/1277 Test #1129: macos_empty_tls ...........................................................................................................   Passed    0.32 sec
          Start 1131: linux_fixed_base
1128/1277 Test #1130: linux_entry_argv ..........................................................................................................   Passed    0.29 sec
          Start 1132: linux_main_stack_entry
--
 780/1277 Test #1117: call_zero_padding .........................................................................................................***Failed    0.28 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-8kllo5_t\\call-zero-padding-windows.out'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 52, in <module>
    main()
    ~~~~^^
1073/1277 Test #1074: empty_tls .................................................................................................................***Failed    1.26 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-tls-3_ldfjqc\\empty-image-16-ffffffffffffffff.exe'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_empty_tls.py", line 60, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_empty_tls.py", line 30, in main
    with tempfile.TemporaryDirectory(prefix="anyps5-tls-") as directory:
         ~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\tempfile.py", line 952, in __exit__
    self.cleanup()
    ~~~~~~~~~~~~^^
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\tempfile.py", line 956, in cleanup
    self._rmtree(self.name, ignore_errors=self._ignore_cleanup_errors)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\tempfile.py", line 936, in _rmtree
    _shutil.rmtree(name, onexc=onexc)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 790, in rmtree
--
   6/1277 Test #1074: empty_tls .................................................................................................................***Failed    1.21 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-tls-b63r3n_j\\empty-image-16-ffffffffffffffff.exe'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_empty_tls.py", line 60, in <module>
    main()
    ~~~~^^
1047/1277 Test #1048: executable_module_imports_rejected ........................................................................................***Failed    2.52 sec
Traceb
```
