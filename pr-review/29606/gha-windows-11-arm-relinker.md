# #29606 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47880158055
head cf0cac648a merged into main b3fa8ca8d6 as de6669230c; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 40s, failed targets 0; run 1: 98% tests passed, 21 tests failed out of 1234; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_SelectBuildTests weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: select_tests_FixtureBuildTests windows_sparse_load
failed in one of the two runs only (not counted): build_changed_guest_tests windows_bss

## failure output
```
13/1234 Test   #11: build_changed_guest_tests .................................................................................................   Passed   16.05 sec
          Start   17: shader_cache_runtime_sources_shard_4
  14/1234 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed   16.05 sec
          Start   18: shader_cache_runtime_sources_shard_5
  15/1234 Test   #14: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   15.55 sec
          Start   19: shader_cache_runtime_sources_shard_6
  16/1234 Test   #17: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    8.29 sec
          Start   20: tools_nid_name_audit
  17/1234 Test   #20: tools_nid_name_audit ......................................................................................................   Passed    0.99 sec
          Start   21: run_report_summary
  18/1234 Test   #16: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   11.65 sec
          Start   22: frame_timing_report
  19/1234 Test   #22: frame_timing_report .......................................................................................................   Passed    0.17 sec
          Start   23: tools_library_oracle
  20/1234 Test   #23: tools_library_oracle ......................................................................................................   Passed    0.21 sec
          Start   24: tools_frame_capture_minimize
  21/1234 Test   #21: run_report_summary ........................................................................................................   Passed    2.78 sec
          Start   25: tools_patch_advisor_json
  22/1234 Test   #25: tools_patch_advisor_json ..................................................................................................   Passed    0.36 sec
          Start   26: tools_suggest_patches
  23/1234 Test   #18: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed   12.35 sec
          Start   27: pr_overlap_encoding
  24/1234 Test   #26: tools_suggest_patches .....................................................................................................   Passed    1.31 sec
          Start   28: pr_overlap_dependencies
  25/1234 Test   #28: pr_overlap_dependencies ...................................................................................................   Passed    0.27 sec
          Start   29: pr_overlap_tools
--
  42/1234 Test   #11: build_changed_guest_tests .................................................................................................***Failed   13.85 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpcmofd07o\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpprpxukgl\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpftisqwkx\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp1qz5te3l\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[2/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[3/4] Linking C executable guest_timed_join_tests.exe
[4/4] Linking C executable relinker.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            373 / 374 (99.73%)
    Direct:        373 / 373 (100.0%)
    Preprocessed:    0 / 373 ( 0.00%)
1073/1234 Test #1074: call_zero_padding .........................................................................................................   Passed    0.28 sec
          Start 1077: linux_load_bounds
1074/1234 Test #1075: macos_tls_alu .............................................................................................................   Passed    0.42 sec
          Start 1078: linux_eh_frame_header
1075/1234 Test #1076: linux_load_alignment ......................................................................................................   Passed    0.41 sec
          Start 1079: linux_dynamic_strings
1076/1234 Test #1079: linux_dynamic_strings .....................................................................................................   Passed    0.59 sec
          Start 1080: guest_runpath
1077/1234 Test #1077: linux_load_bounds .........................................................................................................   Passed    2.52 sec
          Start 1081: executable_segments
1078/1234 Test #1080: guest_runpath .............................................................................................................   Passed    1.81 sec
          Start 1082: linux_executable_exports
1079/1234 Test #1078: linux_eh_frame_header .....................................................................................................   Passed    3.06 sec
          Start 1083: executable_tls_relocations
1080/1234 Test #1073: ignored_string_segments ...................................................................................................   Passed    4.59 sec
          Start 1084: executable_export_bounds
1081/1234 Test #1082: linux_executable_exports ...............................................................................
```
