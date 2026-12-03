# #28352 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47044198129
head dda108ddba merged into main cde48b5800 as ebf9483fdb; runner win11-vs2026-arm64 20261123.225.2; WinLibs GCC 15.2.0
build rc 0 in 421s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_FixtureBuildTests select_tests_SelectBuildTests weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: build_changed_guest_tests windows_bss
failed in one of the two runs only (not counted): windows_runpath

## failure output
```
13/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   14.68 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp23w5r5xm\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpj6sf3gle\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpf0j4hgo4\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpglyyijq_\\indices.txt']' returned non-zero exit status 8.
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
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpc9w4mvku/build
    Start 1: guest_timed_join_import_libkernel_sys
    Start 2: guest_timed_join_import_libkernel_web
1/2 Test #1: guest_timed_join_import_libkernel_sys ...   Passed    0.25 sec
2/2 Test #2: guest_timed_join_import_libkernel_web ...   Passed    0.25 sec

100% tests passed, 0 tests failed out of 2

--
   3/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   12.84 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp_jsyghzv\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp23f1ceic\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpihjk3d5w\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpum9hrwu8\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         32 / 100 (32.00%)
    Preprocessed:   68 / 100 (68.00%)
 974/1172 Test  #974: empty_tls .................................................................................................................***Failed    1.03 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-tls-fn40yd8a\\empty-image-16-ffffffffffffffff.exe'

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
   7/1172 Test  #974: empty_tls .................................................................................................................***Failed    1.42 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-tls-hgw30aqg\\empty-image-16-ffffffffffffffff.exe'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_empty_tls.py", line 60, in <module>
    main()
    ~~~~^^
1141/1172 Test #1144: guest_gnu_hash_import_only ................................................................................................***Failed    0.34 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
```
