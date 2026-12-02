# #24217 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46866128282
head 44f710109b merged into main fc294cbbb5 as 2af57c59da; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2964s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7499; run 2: 99% tests passed, 1 tests failed out of 7499
failing on main too: none
new failures: prx_thread_local_destructors

## failure output
```
1169/7499 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   13.08 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libc.prx: __emutls_get_address_nid_postfix registers a thread_local destructor



          Start 1171: guest_kernel_sys_ktimer_exit_armed
1170/7499 Test #1171: guest_kernel_sys_ktimer_exit_armed ........................................................................................   Passed    0.07 sec
          Start 1172: guest_kernel_sys_ktimer_exit_deleted
1171/7499 Test #1172: guest_kernel_sys_ktimer_exit_deleted ......................................................................................   Passed    0.11 sec
          Start 1173: guest_kernel_timer_gettime_bounds
1172/7499 Test #1173: guest_kernel_timer_gettime_bounds .........................................................................................   Passed    0.04 sec
          Start 1174: guest_crt
1173/7499 Test #1174: guest_crt .................................................................................................................   Passed    0.04 sec
          Start 1175: guest_kernel_sys_aio
1174/7499 Test #1170: guest_kernel_sys_ktimer ...................................................................................................   Passed    0.73 sec
          Start 1176: guest_kernel_sys_cpuset
1175/7499 Test #1176: guest_kernel_sys_cpuset ...................................................................................................   Passed    0.05 sec
          Start 1177: guest_kernel_process_exports
1176/7499 Test #1177: guest_kernel_process_exports ..............................................................................................   Passed    0.04 sec
          Start 1178: guest_kernel_process_exports_patched
1177/7499 Test #1178: guest_kernel_process_exports_patched ......................................................................................   Passed    0.04 sec
          Start 1179: guest_posix_random
--
   3/7499 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   11.88 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libc.prx: __emutls_get_address_nid_postfix registers a thread_local destructor



          Start 4354: guest_ces_unicode
   4/7499 Test #4355: guest_ces_unicode_module ..................................................................................................   Passed   68.56 sec
          Start 6935: guest_file_vector
   5/7499 Test #4359: guest_ces_wide_module .....................................................................................................   Passed   79.63 sec
```
