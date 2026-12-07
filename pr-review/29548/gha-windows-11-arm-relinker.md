# #29548 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47817885303
head e77fa0404e merged into main 65164012bc as 8b6ee2d193; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 455s, failed targets 0; run 1: 98% tests passed, 23 tests failed out of 1234; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_FixtureBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_runpath windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: reloc_table_bounds
failed in one of the two runs only (not counted): select_tests_SelectBuildTests

## failure output
```
13/1234 Test   #11: build_changed_guest_tests .................................................................................................   Passed   18.99 sec
          Start   17: shader_cache_runtime_sources_shard_4
  14/1234 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed   18.07 sec
          Start   18: shader_cache_runtime_sources_shard_5
  15/1234 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   17.32 sec
          Start   19: shader_cache_runtime_sources_shard_6
  16/1234 Test   #17: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    9.83 sec
          Start   20: tools_nid_name_audit
  17/1234 Test   #20: tools_nid_name_audit ......................................................................................................   Passed    0.93 sec
          Start   21: run_report_summary
  18/1234 Test   #16: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   13.72 sec
          Start   22: frame_timing_report
  19/1234 Test   #22: frame_timing_report .......................................................................................................   Passed    0.21 sec
          Start   23: tools_library_oracle
  20/1234 Test   #23: tools_library_oracle ......................................................................................................   Passed    0.25 sec
          Start   24: tools_frame_capture_minimize
  21/1234 Test   #21: run_report_summary ........................................................................................................   Passed    3.23 sec
          Start   25: tools_patch_advisor_json
  22/1234 Test   #25: tools_patch_advisor_json ..................................................................................................   Passed    0.48 sec
          Start   26: tools_suggest_patches
  23/1234 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed   14.28 sec
          Start   27: pr_overlap_encoding
  24/1234 Test   #27: pr_overlap_encoding .......................................................................................................   Passed    1.62 sec
          Start   28: pr_overlap_dependencies
  25/1234 Test   #26: tools_suggest_patches .....................................................................................................   Passed    1.76 sec
          Start   29: pr_overlap_tools
--
  44/1234 Test   #11: build_changed_guest_tests .................................................................................................***Failed   14.93 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpak_rifb0\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpq_t_tjhc\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpjugkllcw\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpyxv3ryi8\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[2/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            106 / 374 (28.34%)
    Direct:         32 / 106 (30.19%)
    Preprocessed:   74 / 106 (69.81%)
1073/1234 Test #1074: call_zero_padding .........................................................................................................***Failed    0.33 sec
Traceback (most recent call last):
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\shutil.py", line 625, in _rmtree_unsafe
    os.unlink(fullname)
    ~~~~~~~~~^^^^^^^^^^
PermissionError: [WinError 5] Access is denied: 'D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-call-zero-padding-y8367n7d\\call-zero-padding-windows.out'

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
   5/1234 Test #1074: call_zero_padding .........................................................................................................   Passed    0
```
