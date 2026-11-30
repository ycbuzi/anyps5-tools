# #25703 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46461643027
head 1cc583a13b merged into main 9a1d772cf1 as ad2c509bd6; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 674s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7492; run 2: 99% tests passed, 1 tests failed out of 7492
failing on main too: none
new failures: prx_thread_local_destructors

## failure output
```
1191/7492 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   12.53 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddressSanitizer.prx: _ZN4Asan7Runtime19ReportRangesOverlapEPKcyyyyyyy registers a thread_local destructor
    libSceAddressSanitizer.prx: _ZN4Asan7Runtime12_GLOBAL__N_1L13CurrentThreadEv registers a thread_local destructor



          Start 1193: guest_legacy_freetype_new_glyph_nid
1192/7492 Test #1191: guest_division_prx_abi ....................................................................................................   Passed    0.03 sec
          Start 1194: guest_freetype_curve_bounds
1193/7492 Test #1192: guest_legacy_freetype_new_glyph ...........................................................................................   Passed    0.05 sec
          Start 1195: guest_webrtc_file_wrapper
1194/7492 Test #1193: guest_legacy_freetype_new_glyph_nid .......................................................................................   Passed    0.06 sec
          Start 1196: guest_np_partner_subscription
1195/7492 Test #1196: guest_np_partner_subscription .............................................................................................   Passed    0.03 sec
          Start 1197: guest_front_panel_display
1196/7492 Test #1197: guest_front_panel_display .................................................................................................   Passed    0.01 sec
          Start 1198: guest_app_checker
1197/7492 Test #1195: guest_webrtc_file_wrapper .................................................................................................   Passed    0.08 sec
          Start 1199: guest_hub_app_util
1198/7492 Test #1198: guest_app_checker .........................................................................................................   Passed    0.02 sec
          Start 1200: guest_hub_app_util_ps_subscriptions
1199/7492 Test #1194: guest_freetype_curve_bounds ...............................................................................................   Passed    0.13 sec
--
   3/7492 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   11.30 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddressSanitizer.prx: _ZN4Asan7Runtime19ReportRangesOverlapEPKcyyyyyyy registers a thread_local destructor
    libSceAddressSanitizer.prx: _ZN4Asan7Runtime12_GLOBAL__N_1L13CurrentThreadEv registers a thread_local destructor



          Start 4347: guest_ces_unicode
   4/7492 Test #6928: guest_file_vector .........................................................................................................   Passed   52.03 sec
          Start 4348: guest_ces_unicode_module
```
