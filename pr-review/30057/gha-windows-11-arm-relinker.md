# #30057 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48632598881
head 604cef494d merged into main 27072f1c4f as b33049d40a; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 119s, failed targets 0; run 1: 98% tests passed, 25 tests failed out of 1288; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected f16c_lowering fma_double_lowering fma_lowering guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_FixtureBuildTests select_tests_SelectBuildTests weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_named_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: windows_bss

## failure output
```
13/1288 Test   #12: build_changed_guest_tests .................................................................................................   Passed   18.08 sec
          Start   17: shader_cache_runtime_sources_shard_3
  14/1288 Test   #15: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   16.15 sec
          Start   18: shader_cache_runtime_sources_shard_4
  15/1288 Test   #16: shader_cache_runtime_sources_shard_2 ......................................................................................   Passed   15.85 sec
          Start   19: shader_cache_runtime_sources_shard_5
  16/1288 Test   #17: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed    5.99 sec
          Start   20: shader_cache_runtime_sources_shard_6
  17/1288 Test   #14: shader_cache_runtime_sources ..............................................................................................   Passed   23.53 sec
          Start   21: tools_nid_name_audit
  18/1288 Test   #21: tools_nid_name_audit ......................................................................................................   Passed    0.39 sec
          Start   22: run_report_summary
  19/1288 Test   #22: run_report_summary ........................................................................................................   Passed    2.92 sec
          Start   23: frame_timing_report
  20/1288 Test   #23: frame_timing_report .......................................................................................................   Passed    0.14 sec
          Start   24: tools_library_oracle
  21/1288 Test   #24: tools_library_oracle ......................................................................................................   Passed    0.25 sec
          Start   25: tools_frame_capture_minimize
  22/1288 Test   #19: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed   12.68 sec
          Start   26: tools_patch_advisor_json
  23/1288 Test   #26: tools_patch_advisor_json ..................................................................................................   Passed    0.40 sec
          Start   27: tools_suggest_patches
  24/1288 Test   #18: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed   15.12 sec
          Start   28: pr_overlap_encoding
  25/1288 Test   #27: tools_suggest_patches .....................................................................................................   Passed    1.51 sec
          Start   29: pr_overlap_dependencies
--
  48/1288 Test   #12: build_changed_guest_tests .................................................................................................***Failed   15.33 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpos6jh2af\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpr7r7ter7\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpn_nvozyn\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpoevmspv0\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   386 / 386 (100.0%)
  Hits:            352 / 386 (91.19%)
    Direct:        347 / 352 (98.58%)
    Preprocessed:    5 / 352 ( 1.42%)
1126/1288 Test #1127: call_zero_padding .........................................................................................................***Failed    0.30 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-em3tt40c\\call-zero-padding-windows.out'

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
   9/1288 Test #1127: call_zero_padding ...................................................................................................
```
