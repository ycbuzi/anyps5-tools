# #29002 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48608670497
head 6b3cc95113 merged into main 0f97b267fc as 409a03866e; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1314s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8448; run 2: 99% tests passed, 1 tests failed out of 8448
failing on main too: none
new failures: prx_thread_local_destructors

## failure output
```
2078/8448 Test #1459: prx_thread_local_destructors ..............................................................................................***Failed   30.55 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAgcDriver.prx: __tls_init registers a thread_local destructor



          Start 2080: windows_timed_dump_output_report_deadline
2079/8448 Test #2077: windows_abort_report_deadline .............................................................................................   Passed   10.03 sec
          Start 2081: windows_overlapping_reports_report_deadline
2080/8448 Test #2078: windows_abort_return_report_deadline ......................................................................................   Passed   11.04 sec
          Start 2082: windows_timed_dump_flush_report_deadline
2081/8448 Test #2079: windows_timed_dump_report_deadline ........................................................................................   Passed   12.09 sec
          Start 2083: windows_timed_dump_blocked_flush_report_deadline
2082/8448 Test #2080: windows_timed_dump_output_report_deadline .................................................................................   Passed   12.08 sec
          Start 2084: guest_abstract_local
2083/8448 Test #2084: guest_abstract_local ......................................................................................................   Passed    0.02 sec
          Start 2085: guest_abstract_storage_consts
2084/8448 Test #2085: guest_abstract_storage_consts .............................................................................................   Passed    0.02 sec
          Start 2086: guest_abstract_twitter
2085/8448 Test #2086: guest_abstract_twitter ....................................................................................................   Passed    0.02 sec
          Start 2087: guest_ac3_enc
2086/8448 Test #2087: guest_ac3_enc .............................................................................................................   Passed    0.05 sec
          Start 2088: agc_initialization
--
   5/8448 Test #1459: prx_thread_local_destructors ..............................................................................................***Failed   22.44 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAgcDriver.prx: __tls_init registers a thread_local destructor



          Start  203: performance_bisect
   6/8448 Test  #965: frame_replay_compare ......................................................................................................   Passed   17.60 sec
          Start 5075: guest_avplayer
   7/8448 Test #7851: guest_file_vector_large_writes ............................................................................................   Passed   35.95 sec
```
