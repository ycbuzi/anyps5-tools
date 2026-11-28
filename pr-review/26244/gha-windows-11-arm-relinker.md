# #26244 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45199076270
head 7c6168320a merged into main 19f850d562 as 093532f272; runner win11-vs2026-arm64 20261115.219.1; WinLibs GCC 15.2.0
build rc 0 in 43s, failed targets 0; run 1: 99% tests passed, 16 tests failed out of 1109; run 2: 99% tests passed, 15 tests failed out of 1109
failing on main too: call_zero_padding empty_tls guest_module_dir guest_tls select_tests_SelectBuildTests windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests

## failure output
```
959/1109 Test  #960: call_zero_padding .........................................................................................................   Passed    0.24 sec
          Start  963: linux_load_bounds
 960/1109 Test  #961: macos_tls_alu .............................................................................................................   Passed    0.36 sec
          Start  964: linux_eh_frame_header
 961/1109 Test  #962: linux_load_alignment ......................................................................................................   Passed    0.36 sec
          Start  965: linux_dynamic_strings
 962/1109 Test  #965: linux_dynamic_strings .....................................................................................................   Passed    0.50 sec
          Start  966: guest_runpath
 963/1109 Test  #963: linux_load_bounds .........................................................................................................   Passed    2.01 sec
          Start  967: executable_segments
 964/1109 Test  #966: guest_runpath .............................................................................................................   Passed    1.54 sec
          Start  968: linux_executable_exports
 965/1109 Test  #964: linux_eh_frame_header .....................................................................................................   Passed    2.52 sec
          Start  969: executable_tls_relocations
 966/1109 Test  #959: ignored_string_segments ...................................................................................................   Passed    3.68 sec
          Start  970: executable_export_bounds
 967/1109 Test  #968: linux_executable_exports ..................................................................................................   Passed    2.26 sec
          Start  971: executable_export_attributes
 968/1109 Test  #967: executable_segments .......................................................................................................   Passed    5.94 sec
          Start  972: macos_empty_tls
 969/1109 Test  #972: macos_empty_tls ...........................................................................................................   Passed    0.47 sec
          Start  973: linux_entry_argv
 970/1109 Test  #971: executable_export_attributes ..............................................................................................   Passed    3.99 sec
          Start  974: linux_fixed_base
 971/1109 Test  #973: linux_entry_argv ..........................................................................................................   Passed    0.32 sec
          Start  975: linux_main_stack_entry
--
 846/1109 Test  #960: call_zero_padding .........................................................................................................***Failed    0.27 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'C:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-6gyvocrc\\call-zero-padding-windows.out'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 52, in <module>
    main()
    ~~~~^^
 916/1109 Test  #917: empty_tls .................................................................................................................***Failed    1.10 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'C:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-tls-ih72fvkk\\empty-image-16-ffffffffffffffff.exe'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_empty_tls.py", line 60, in <module>
    main()
    ~~~~^^
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_empty_tls.py", line 30, in main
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
   5/1109 Test  #917: empty_tls .................................................................................................................***Failed    1.50 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'C:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-tls-sx3lk4da\\empty-image-16-ffffffffffffffff.exe'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_empty_tls.py", line 60, in <module>
    main()
    ~~~~^^
 998/1109 Test  #999: guest_module_dir ..........................................................................................................***Failed    2.96 sec
Traceba
```
