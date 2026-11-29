# #28225 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46254108751
head 23aef14aaa merged into main 55106ef002 as 037762c434; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 1043s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7444; run 2: 99% tests passed, 1 tests failed out of 7444
failing on main too: none
new failures: guest_app_archive_present

## failure output
```
1282/7444 Test #1280: guest_app_archive_present .................................................................................................***Failed    0.04 sec
access for writing to an archived file did not throw

          Start 1284: guest_array_callbacks
1283/7444 Test #1282: guest_app_archive_damaged .................................................................................................   Passed    0.03 sec
          Start 1285: guest_strncmp_boundary
1284/7444 Test #1283: guest_app_archive_invalid .................................................................................................   Passed    0.03 sec
          Start 1286: guest_dynamic_cast
1285/7444 Test #1284: guest_array_callbacks .....................................................................................................   Passed    0.03 sec
          Start 1287: windows_guest_main_stack_failure
1286/7444 Test #1285: guest_strncmp_boundary ....................................................................................................   Passed    0.02 sec
          Start 1288: windows_guest_main_stack
1287/7444 Test #1286: guest_dynamic_cast ........................................................................................................   Passed    0.02 sec
          Start 1289: windows_guest_main_stack_entry
1288/7444 Test #1287: windows_guest_main_stack_failure ..........................................................................................   Passed    0.02 sec
          Start 1290: guest_time_conversion
1289/7444 Test #1288: windows_guest_main_stack ..................................................................................................   Passed    0.03 sec
          Start 1291: guest_timespec_get
1290/7444 Test #1291: guest_timespec_get ........................................................................................................   Passed    0.02 sec
          Start 1292: guest_mktime
1291/7444 Test #1292: guest_mktime ..............................................................................................................   Passed    0.11 sec
          Start 1293: guest_strcpy_extent
1292/7444 Test #1293: guest_strcpy_extent .......................................................................................................   Passed    0.02 sec
          Start 1294: guest_time_return
1293/7444 Test #1294: guest_time_return .........................................................................................................   Passed    0.02 sec
          Start 1295: guest_libcxx_plain_mutex
--
   1/7444 Test #1280: guest_app_archive_present .................................................................................................***Failed    0.03 sec
access for writing to an archived file did not throw

          Start 4318: guest_ces_wide_module
   2/7444 Test #3998: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start 4317: guest_ces_wide
   3/7444 Test #3248: agc_driver_pm4_replay .....................................................................................................   Passed    0.32 sec
          Start 4313: guest_ces_unicode
   4/7444 Test #6880: guest_file_vector .........................................................................................................   Passed   43.57 sec
          Start 4314: guest_ces_unicode_module
   5/7444 Test #4313: guest_ces_unicode .........................................................................................................   Passed   46.26 sec
          Start 6710: guest_pthread_mutex_contention
   6/7444 Test #4317: guest_ces_wide ............................................................................................................   Passed   54.92 sec
```
