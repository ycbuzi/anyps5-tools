# #27119 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45549817725
head ef7ed3fd2e merged into main a39b73ebe0 as 607b589826; runner win11-vs2026-arm64 20261115.219.1; WinLibs GCC 15.2.0
build rc 0 in 39s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 5; run 2: 100% tests passed, 0 tests failed out of 5
failing on main too: build_changed_guest_tests call_zero_padding empty_tls guest_module_dir guest_tls select_tests_SelectBuildTests windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests

## failure output
```
12/1144 Test   #11: build_changed_guest_tests .................................................................................................***Failed   11.31 sec
............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpakcasz6w\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpn22nmxvk\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpwihyfjgk\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp5_ji6t4_\\indices.txt']' returned non-zero exit status 8.
...ninja: no work to do.
[1/2] Building C object CMakeFiles/producer.dir/marker.c.obj
[2/2] Linking C executable producer.exe
[1/8] Building C object CMakeFiles/aux_producer.dir/marker.c.obj
[2/8] Building C object CMakeFiles/validator.dir/marker.c.obj
[3/8] Building C object CMakeFiles/verifier.dir/marker.c.obj
[4/8] Building C object CMakeFiles/cleaner.dir/marker.c.obj
[5/8] Linking C executable aux_producer.exe
[6/8] Linking C executable validator.exe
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
Test project C:/Users/RUNNER~1/AppData/Local/Temp/tmpkzv3xa3n/build
    Start 1: produce
--
  11/1144 Test   #11: build_changed_guest_tests .................................................................................................***Failed    8.81 sec
............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp2ud81qkv\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpii_a7tl_\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmphgbxf4vd\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp55j5lnof\\indices.txt']' returned non-zero exit status 8.
...ninja: no work to do.
[1/2] Building C object CMakeFiles/producer.dir/marker.c.obj
[2/2] Linking C executable producer.exe
[1/8] Building C object CMakeFiles/validator.dir/marker.c.obj
[2/8] Building C object CMakeFiles/aux_producer.dir/marker.c.obj
[3/8] Building C object CMakeFiles/verifier.dir/marker.c.obj
[4/8] Building C object CMakeFiles/cleaner.dir/marker.c.obj
[5/8] Linking C executable aux_producer.exe
[6/8] Linking C executable validator.exe
 994/1144 Test  #995: call_zero_padding .........................................................................................................***Failed    0.46 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'C:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-o9wusdu3\\call-zero-padding-windows.out'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 52, in <module>
    main()
    ~~~~^^
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 37, in main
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
   4/1144 Test  #995: call_zero_padding .........................................................................................................***Failed    0.38 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'C:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-1tp3p_ji\\call-zero-padding-windows.out'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_call_zero_padding.py", line 52, in <module>
    main()
    ~~~~^^
 953/1144 Test  #952: empty_tls .................................................................................................................***Failed    1.10 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
  
```
