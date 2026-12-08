# #22178 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47967658468
head d0ff6eaf6a merged into main 559774628b as ce9c331196; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 439s, failed targets 0; run 1: 98% tests passed, 21 tests failed out of 1242; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: test_script_registration

## failure output
```
13/1242 Test   #12: build_changed_guest_tests .................................................................................................   Passed   15.71 sec
          Start   17: shader_cache_runtime_sources_shard_3
  14/1242 Test   #16: shader_cache_runtime_sources_shard_2 ......................................................................................   Passed   12.51 sec
          Start   18: shader_cache_runtime_sources_shard_4
  15/1242 Test   #15: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   16.27 sec
          Start   19: shader_cache_runtime_sources_shard_5
  16/1242 Test   #14: shader_cache_runtime_sources ..............................................................................................   Passed   16.96 sec
          Start   20: shader_cache_runtime_sources_shard_6
  17/1242 Test   #18: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    9.80 sec
          Start   21: tools_nid_name_audit
  18/1242 Test   #21: tools_nid_name_audit ......................................................................................................   Passed    0.34 sec
          Start   22: run_report_summary
  19/1242 Test   #17: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   12.89 sec
          Start   23: frame_timing_report
  20/1242 Test   #23: frame_timing_report .......................................................................................................   Passed    0.15 sec
          Start   24: tools_library_oracle
  21/1242 Test   #24: tools_library_oracle ......................................................................................................   Passed    0.25 sec
          Start   25: tools_frame_capture_minimize
  22/1242 Test   #22: run_report_summary ........................................................................................................   Passed    3.23 sec
          Start   26: tools_patch_advisor_json
  23/1242 Test   #26: tools_patch_advisor_json ..................................................................................................   Passed    0.43 sec
          Start   27: tools_suggest_patches
  24/1242 Test   #27: tools_suggest_patches .....................................................................................................   Passed    1.75 sec
          Start   28: pr_overlap_encoding
  25/1242 Test   #28: pr_overlap_encoding .......................................................................................................   Passed    1.38 sec
          Start   29: pr_overlap_dependencies
--
  49/1242 Test   #12: build_changed_guest_tests .................................................................................................***Failed   13.91 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpzboxj7_2\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmppqk__ko1\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpsu2mnd2a\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmplxzt6ylj\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            106 / 374 (28.34%)
    Direct:         33 / 106 (31.13%)
    Preprocessed:   73 / 106 (68.87%)
1081/1242 Test #1082: call_zero_padding .........................................................................................................***Failed    0.32 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-hz3i1gjl\\call-zero-padding-windows.out'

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
   6/1242 Test #1082: call_zero_padding ...................................................................................................
```
