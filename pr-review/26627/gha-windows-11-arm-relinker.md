# #26627 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47009050241
head 63cecc21bf merged into main ac7ee4bb72 as 26d2dc3c1f; runner win11-vs2026-arm64 20261123.225.2; WinLibs GCC 15.2.0
build rc 0 in 45s, failed targets 0; run 1: 98% tests passed, 18 tests failed out of 1172; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: guest_gnu_hash
failed in one of the two runs only (not counted): call_zero_padding select_tests_SelectBuildTests windows_runpath

## failure output
```
13/1172 Test   #11: build_changed_guest_tests .................................................................................................   Passed   13.90 sec
          Start   17: shader_cache_runtime_sources_shard_4
  14/1172 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed   15.18 sec
          Start   18: shader_cache_runtime_sources_shard_5
  15/1172 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   14.17 sec
          Start   19: shader_cache_runtime_sources_shard_6
  16/1172 Test   #17: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    8.69 sec
          Start   20: tools_nid_name_audit
  17/1172 Test   #20: tools_nid_name_audit ......................................................................................................   Passed    0.80 sec
          Start   21: run_report_summary
  18/1172 Test   #16: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   11.58 sec
          Start   22: pr_overlap_encoding
  19/1172 Test   #22: pr_overlap_encoding .......................................................................................................   Passed    1.14 sec
          Start   23: pr_overlap_dependencies
  20/1172 Test   #23: pr_overlap_dependencies ...................................................................................................   Passed    0.28 sec
          Start   24: pr_overlap_tools
  21/1172 Test   #21: run_report_summary ........................................................................................................   Passed    2.35 sec
          Start   25: pr_labels
  22/1172 Test   #25: pr_labels .................................................................................................................   Passed    0.31 sec
          Start   26: progress_history_date_window
  23/1172 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed   12.36 sec
          Start   27: pr_ready
  24/1172 Test   #27: pr_ready ..................................................................................................................   Passed    0.23 sec
          Start   28: pr_unchanged
  25/1172 Test   #26: progress_history_date_window ..............................................................................................   Passed    2.49 sec
          Start   29: progress_history
--
  45/1172 Test   #11: build_changed_guest_tests .................................................................................................***Failed   11.12 sec
.............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpbt0lvcjq\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpnp49z7xn\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpyj24pyb_\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpqsdunqez\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[2/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   363 / 363 (100.0%)
  Hits:            362 / 363 (99.72%)
    Direct:        362 / 362 (100.0%)
    Preprocessed:    0 / 362 ( 0.00%)
1016/1172 Test #1017: call_zero_padding .........................................................................................................   Passed    0.25 sec
          Start 1020: linux_load_bounds
1017/1172 Test #1018: macos_tls_alu .............................................................................................................   Passed    0.38 sec
          Start 1021: linux_eh_frame_header
1018/1172 Test #1019: linux_load_alignment ......................................................................................................   Passed    0.38 sec
          Start 1022: linux_dynamic_strings
1019/1172 Test #1022: linux_dynamic_strings .....................................................................................................   Passed    0.51 sec
          Start 1023: guest_runpath
1020/1172 Test #1020: linux_load_bounds .........................................................................................................   Passed    2.17 sec
          Start 1024: executable_segments
1021/1172 Test #1023: guest_runpath .............................................................................................................   Passed    1.60 sec
          Start 1025: linux_executable_exports
1022/1172 Test #1021: linux_eh_frame_header .....................................................................................................   Passed    2.69 sec
          Start 1026: executable_tls_relocations
1023/1172 Test #1016: ignored_string_segments ...................................................................................................   Passed    4.12 sec
          Start 1027: executable_export_bounds
1024/1172 Test #1025: linux_executable_exports ..................................................................................................   Passed    2.49 sec
```
