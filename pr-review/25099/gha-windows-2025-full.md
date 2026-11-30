# #25099 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46317293605
head 2ed1fbb49e merged into main 1f27e2abfa as 13ba322ec2; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 732s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7462; run 2: 99% tests passed, 1 tests failed out of 7462
failing on main too: none
new failures: prx_thread_local_destructors

## failure output
```
1158/7462 Test #1155: prx_thread_local_destructors ..............................................................................................***Failed   12.06 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libc.prx: __cxa_guard_acquire_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_release_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_abort_nid_postfix registers a thread_local destructor
    libc.prx: _ZTHN9LibcGuard5stackE registers a thread_local destructor



          Start 1160: thread_local_destructors_unusable_nm
1159/7462 Test #1160: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.05 sec
          Start 1161: guest_np_cpp_web_api_catalog_leaderboards
1160/7462 Test #1161: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.03 sec
          Start 1162: guest_np_cpp_web_api_intrusive_ptr
1161/7462 Test #1162: guest_np_cpp_web_api_intrusive_ptr ........................................................................................   Passed    0.03 sec
          Start 1163: guest_np_cpp_web_api_friends
1162/7462 Test #1163: guest_np_cpp_web_api_friends ..............................................................................................   Passed    0.03 sec
          Start 1164: guest_np_cpp_web_api_signed_out
1163/7462 Test #1164: guest_np_cpp_web_api_signed_out ...........................................................................................   Passed    0.03 sec
          Start 1165: guest_np_cpp_web_api_offline
1164/7462 Test #1165: guest_np_cpp_web_api_offline ..............................................................................................   Passed    0.03 sec
          Start 1166: guest_np_cpp_web_api_matches
1165/7462 Test #1166: guest_np_cpp_web_api_matches ..............................................................................................   Passed    0.06 sec
--
   3/7462 Test #1155: prx_thread_local_destructors ..............................................................................................***Failed   10.91 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libc.prx: __cxa_guard_acquire_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_release_nid_postfix registers a thread_local destructor
    libc.prx: __cxa_guard_abort_nid_postfix registers a thread_local destructor
    libc.prx: _ZTHN9LibcGuard5stackE registers a thread_local destructor



          Start 4332: guest_ces_unicode_module
```
