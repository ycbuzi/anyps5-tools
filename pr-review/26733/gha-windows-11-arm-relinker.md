# #26733 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47009050241
head 5e69cd05b1 merged into main ac7ee4bb72 as 3e22cefe37; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 41s, failed targets 0; run 1: 98% tests passed, 18 tests failed out of 1172; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: call_zero_padding
failed in one of the two runs only (not counted): select_tests_FixtureBuildTests select_tests_SelectBuildTests windows_runpath

## failure output
```
13/1172 Test   #11: build_changed_guest_tests .................................................................................................   Passed   14.77 sec
          Start   17: shader_cache_runtime_sources_shard_4
  14/1172 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed   15.40 sec
          Start   18: shader_cache_runtime_sources_shard_5
  15/1172 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   14.53 sec
          Start   19: shader_cache_runtime_sources_shard_6
  16/1172 Test   #17: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    9.09 sec
          Start   20: tools_nid_name_audit
  17/1172 Test   #20: tools_nid_name_audit ......................................................................................................   Passed    0.73 sec
          Start   21: run_report_summary
  18/1172 Test   #16: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   11.62 sec
          Start   22: pr_overlap_encoding
  19/1172 Test   #22: pr_overlap_encoding .......................................................................................................   Passed    1.32 sec
          Start   23: pr_overlap_dependencies
  20/1172 Test   #23: pr_overlap_dependencies ...................................................................................................   Passed    0.30 sec
          Start   24: pr_overlap_tools
  21/1172 Test   #21: run_report_summary ........................................................................................................   Passed    2.64 sec
          Start   25: pr_labels
  22/1172 Test   #25: pr_labels .................................................................................................................   Passed    0.34 sec
          Start   26: progress_history_date_window
  23/1172 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed   12.90 sec
          Start   27: pr_ready
  24/1172 Test   #27: pr_ready ..................................................................................................................   Passed    0.23 sec
          Start   28: pr_unchanged
  25/1172 Test   #28: pr_unchanged ..............................................................................................................   Passed    0.21 sec
          Start   29: progress_history
--
  47/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   12.25 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmparyk8ngy\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp23gpmwog\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmplzv3tdnx\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpekmtiiv3\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            362 / 363 (99.72%)
    Direct:        362 / 362 (100.0%)
    Preprocessed:    0 / 362 ( 0.00%)
1016/1172 Test #1017: call_zero_padding .........................................................................................................***Failed    0.25 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-h8y6m6wi\\call-zero-padding-windows.out'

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
   3/1172 Test #1017: call_zero_padding .........................................................................................................***Failed    0.28 sec
Traceback (most recent call last
```
