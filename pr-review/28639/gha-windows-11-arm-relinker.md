# #28639 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46866128282
head 8c35bb9d4b merged into main fc294cbbb5 as 9181962508; runner win11-vs2026-arm64 20261123.225.2; WinLibs GCC 15.2.0
build rc 0 in 442s, failed targets 0; run 1: 98% tests passed, 19 tests failed out of 1173; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests

## failure output
```
13/1173 Test   #11: build_changed_guest_tests .................................................................................................   Passed   16.27 sec
          Start   17: shader_cache_runtime_sources_shard_4
  14/1173 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed   17.23 sec
          Start   18: shader_cache_runtime_sources_shard_5
  15/1173 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   16.37 sec
          Start   19: shader_cache_runtime_sources_shard_6
  16/1173 Test   #17: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    9.52 sec
          Start   20: tools_nid_name_audit
  17/1173 Test   #20: tools_nid_name_audit ......................................................................................................   Passed    0.98 sec
          Start   21: run_report_summary
  18/1173 Test   #16: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   12.36 sec
          Start   22: pr_overlap_encoding
  19/1173 Test   #22: pr_overlap_encoding .......................................................................................................   Passed    1.37 sec
          Start   23: pr_overlap_dependencies
  20/1173 Test   #21: run_report_summary ........................................................................................................   Passed    2.58 sec
          Start   24: pr_overlap_tools
  21/1173 Test   #23: pr_overlap_dependencies ...................................................................................................   Passed    0.29 sec
          Start   25: pr_labels
  22/1173 Test   #25: pr_labels .................................................................................................................   Passed    0.31 sec
          Start   26: progress_history_date_window
  23/1173 Test   #26: progress_history_date_window ..............................................................................................   Passed    2.11 sec
          Start   27: pr_ready
  24/1173 Test   #27: pr_ready ..................................................................................................................   Passed    0.22 sec
          Start   28: pr_unchanged
  25/1173 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed   13.79 sec
          Start   29: progress_history
--
  39/1173 Test   #11: build_changed_guest_tests .................................................................................................***Failed   11.37 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpul2fdp56\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpuivxqtus\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmplkzob7o2\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpcaqzaxpa\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            100 / 363 (27.55%)
    Direct:         32 / 100 (32.00%)
    Preprocessed:   68 / 100 (68.00%)
1017/1173 Test #1018: call_zero_padding .........................................................................................................***Failed    0.25 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-8of1jyph\\call-zero-padding-windows.out'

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
   4/1173 Test #1018: call_zero_padding .........................................................................................................   Passed    0.31 sec
          Start 1038: windows_wo
```
