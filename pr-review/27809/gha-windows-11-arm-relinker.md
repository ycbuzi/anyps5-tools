# #27809 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47942549656
head 7d403ce182 merged into main e8dd4e0d22 as 507c2460ed; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 448s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_FixtureBuildTests select_tests_SelectBuildTests weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: executable_tls_relocations

## failure output
```
14/1237 Test   #12: build_changed_guest_tests .................................................................................................***Failed   15.27 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp5ywcrqo2\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp4je2vnti\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmphs_tx3tu\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp5z_ne34x\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            106 / 374 (28.34%)
    Direct:         32 / 106 (30.19%)
    Preprocessed:   74 / 106 (69.81%)
  Misses:          268 / 374 (71.66%)
Local storage:
  Cache size (GB): 0.0 / 2.0 ( 0.53%)
  Hits:            106 / 374 (28.34%)
  Misses:          268 / 374 (71.66%)
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpo2kgr8zf/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.27 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.29 sec

100% tests passed, 0 tests failed out of 2

--
   4/1237 Test   #12: build_changed_guest_tests .................................................................................................***Failed   15.74 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp0jrcou9u\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp7yjgqg2a\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpuz3cpzde\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpifs28rpv\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            106 / 374 (28.34%)
    Direct:         32 / 106 (30.19%)
    Preprocessed:   74 / 106 (69.81%)
1076/1237 Test #1077: call_zero_padding .........................................................................................................***Failed    0.32 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-2fe_ui3h\\call-zero-padding-windows.out'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 52, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 37, in main
    with tempfile.TemporaryDirectory(prefix="anyps5-call-zero-padding-") as directory:
         ~~~~~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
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
   7/1237 Test #1077: call_zero_padding .........................................................................................................***Failed    0.28 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-opjrb0ug\\call-zero-padding-windows.out'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 52, in <module>
    main()
    ~~~~^^
1033/1237 Test #1034: empty_tls .................................................................................................................***Failed    1.28 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm
```
