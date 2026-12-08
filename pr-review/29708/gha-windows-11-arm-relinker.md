# #29708 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48025992681
head 47174a36ca merged into main af61cab999 as a08b02960b; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 76s, failed targets 0; run 1: 98% tests passed, 20 tests failed out of 1246; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_runpath windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: red_zone_framer_execution

## failure output
```
14/1246 Test   #12: build_changed_guest_tests .................................................................................................   Passed   13.50 sec
          Start   18: shader_cache_runtime_sources_shard_4
  15/1246 Test   #15: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   13.69 sec
          Start   19: shader_cache_runtime_sources_shard_5
  16/1246 Test   #14: shader_cache_runtime_sources ..............................................................................................   Passed   14.46 sec
          Start   20: shader_cache_runtime_sources_shard_6
  17/1246 Test   #18: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    9.32 sec
          Start   21: tools_nid_name_audit
  18/1246 Test   #21: tools_nid_name_audit ......................................................................................................   Passed    0.30 sec
          Start   22: run_report_summary
  19/1246 Test   #17: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   12.58 sec
          Start   23: frame_timing_report
  20/1246 Test   #23: frame_timing_report .......................................................................................................   Passed    0.16 sec
          Start   24: tools_library_oracle
  21/1246 Test   #24: tools_library_oracle ......................................................................................................   Passed    0.27 sec
          Start   25: tools_frame_capture_minimize
  22/1246 Test   #22: run_report_summary ........................................................................................................   Passed    3.50 sec
          Start   26: tools_patch_advisor_json
  23/1246 Test   #26: tools_patch_advisor_json ..................................................................................................   Passed    0.55 sec
          Start   27: tools_suggest_patches
  24/1246 Test   #27: tools_suggest_patches .....................................................................................................   Passed    1.67 sec
          Start   28: pr_overlap_encoding
  25/1246 Test   #19: shader_cache_runtime_sources_shard_5 ......................................................................................   Passed   13.85 sec
          Start   29: pr_overlap_dependencies
  26/1246 Test   #29: pr_overlap_dependencies ...................................................................................................   Passed    0.24 sec
          Start   30: pr_overlap_tools
--
  52/1246 Test   #12: build_changed_guest_tests .................................................................................................***Failed   11.69 sec
..............................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp_sumsxhy\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp54v62r2n\\indices.txt']' returned non-zero exit status 2.
..test_build_changed_guest_tests.py: Command 'cmake' returned non-zero exit status 2.
.........test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpouirb6az\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '--repeat', 'until-pass:2', '-I', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmpx8c6fwx6\\indices.txt']' returned non-zero exit status 8.
..ninja: no work to do.
[1/4] Building C object CMakeFiles/guest_timed_join_tests.dir/main.c.obj
[2/4] Building C object CMakeFiles/relinker.dir/main.c.obj
[3/4] Linking C executable relinker.exe
[4/4] Linking C executable guest_timed_join_tests.exe
Cacheable calls:   374 / 374 (100.0%)
  Hits:            349 / 374 (93.32%)
    Direct:        340 / 349 (97.42%)
    Preprocessed:    9 / 349 ( 2.58%)
1084/1246 Test #1086: call_zero_padding .........................................................................................................   Passed    0.28 sec
          Start 1088: linux_load_alignment
1085/1246 Test #1080: tls_function_coverage_alu_cmp .............................................................................................   Passed    0.94 sec
          Start 1089: linux_load_bounds
1086/1246 Test #1087: macos_tls_alu .............................................................................................................   Passed    0.39 sec
          Start 1090: linux_eh_frame_header
1087/1246 Test #1088: linux_load_alignment ......................................................................................................   Passed    0.39 sec
          Start 1091: linux_dynamic_strings
1088/1246 Test #1091: linux_dynamic_strings .....................................................................................................   Passed    0.60 sec
          Start 1092: guest_runpath
1089/1246 Test #1089: linux_load_bounds .........................................................................................................   Passed    2.46 sec
          Start 1093: executable_segments
1090/1246 Test #1092: guest_runpath .............................................................................................................   Passed    1.75 sec
          Start 1094: linux_executable_exports
1091/1246 Test #1090: linux_eh_frame_header .....................................................................................................   Passed    2.99 sec
          Start 1095: executable_tls_relocations
1092/1246 Test #1085: ignored_string_segments ....................................................................................
```
