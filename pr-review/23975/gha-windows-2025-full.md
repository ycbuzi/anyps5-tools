# #23975 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45288594732
head c56bb686e9 merged into main 4119b501a1 as fb2fc35520; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 1 in 658s, failed targets 2; run 1: 99% tests passed, 11 tests failed out of 6822; run 2: 99% tests passed, 12 tests failed out of 6822
failing on main too: none
new failures: net_dontwait_blocking_send net_dontwait_blocking_sendmsg net_dontwait_blocking_sendto net_epoll_lifetime_abort net_epoll_lifetime_close net_epoll_lifetime_control net_epoll_lifetime_delete net_epoll_lifetime_destroy net_epoll_lifetime_modify net_epoll_lifetime_replace net_epoll_lifetime_reuse
failed in one of the two runs only (not counted): guest_sleep_wake

## build errors
```
FAILED: [code=1] tests/net_blocking_send_tests.exe 
C:\Windows\system32\cmd.exe /C "cd . && C:\winlibs\mingw64\bin\g++.exe -O3 -DNDEBUG -Wl,--wrap=main -Wl,--disable-high-entropy-va CMakeFiles/anyps5_windows_test_exit.dir/cmake/WindowsTestExit.cpp.obj CMakeFiles/anyps5_windows_test_manifest.dir/cmake/WindowsManifest.rc.obj core/libs/prx/libSceNet/CMakeFiles/net_blocking_send_tests.dir/__/__/tests/NetBlockingSend.cpp.obj -o tests\net_blocking_send_tests.exe -Wl,--out-implib,core\libs\prx\libSceNet\libnet_blocking_send_tests.dll.a -Wl,--major-image-version,0,--minor-image-version,0  core/libs/libs/implib/liblibSceNetCtl.dll.a  -lws2_32  -liphlpapi  core/libs/libs/implib/liblibkernel.dll.a  core/libs/libs/implib/liblibc.dll.a  -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32 && C:\Windows\system32\cmd.exe /C "cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceNet && C:\winlibs\mingw64\bin\cmake.exe -DDEST_DIR=D:/a/AnyPS5/AnyPS5/build/tests -P D:/a/AnyPS5/AnyPS5/cmake/CopyRuntimeFiles.cmake D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libSceNetCtl.prx D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libkernel.prx D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libc.prx D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe && cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceNet && C:\winlibs\mingw64\bin\objcopy.exe --rename-section .eh_frame=.ehfram --rename-section .eh_fram=.ehfram D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe""
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceNet/CMakeFiles/net_blocking_send_tests.dir/__/__/tests/NetBlockingSend.cpp.obj:NetBlockingSend.cpp:(.text+0x25906): undefined reference to `DnsOverride::LookupOverride(char const*, std::array<unsigned char, 4ull>&)'
collect2.exe: error: ld returned 1 exit status
[11148/12064] Linking CXX executable tests\guest_sce_net_linger_tests.exe
[11149/12064] Linking CXX executable tests\guest_net_keepalive_tests.exe
[11150/12064] Linking CXX executable tests\guest_datagram_receive_tests.exe
[11151/12064] Linking CXX executable tests\guest_net_dns_info_tests.exe
[11152/12064] Linking CXX executable tests\guest_net_kernel_forwards_tests.exe
--
FAILED: [code=1] tests/net_epoll_lifetime_tests.exe 
C:\Windows\system32\cmd.exe /C "cd . && C:\winlibs\mingw64\bin\g++.exe -O3 -DNDEBUG -Wl,--wrap=main -Wl,--disable-high-entropy-va CMakeFiles/anyps5_windows_test_exit.dir/cmake/WindowsTestExit.cpp.obj CMakeFiles/anyps5_windows_test_manifest.dir/cmake/WindowsManifest.rc.obj core/libs/prx/libSceNet/CMakeFiles/net_epoll_lifetime_tests.dir/__/__/tests/NetEpollLifetime.cpp.obj -o tests\net_epoll_lifetime_tests.exe -Wl,--out-implib,core\libs\prx\libSceNet\libnet_epoll_lifetime_tests.dll.a -Wl,--major-image-version,0,--minor-image-version,0  core/libs/libs/implib/liblibSceNetCtl.dll.a  -lws2_32  -liphlpapi  core/libs/libs/implib/liblibkernel.dll.a  core/libs/libs/implib/liblibc.dll.a  -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32 && C:\Windows\system32\cmd.exe /C "cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceNet && C:\winlibs\mingw64\bin\cmake.exe -DDEST_DIR=D:/a/AnyPS5/AnyPS5/build/tests -P D:/a/AnyPS5/AnyPS5/cmake/CopyRuntimeFiles.cmake D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libSceNetCtl.prx D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libkernel.prx D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libc.prx D:/a/AnyPS5/AnyPS5/build/tests/net_epoll_lifetime_tests.exe && cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceNet && C:\winlibs\mingw64\bin\objcopy.exe --rename-section .eh_frame=.ehfram --rename-section .eh_fram=.ehfram D:/a/AnyPS5/AnyPS5/build/tests/net_epoll_lifetime_tests.exe""
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceNet/CMakeFiles/net_epoll_lifetime_tests.dir/__/__/tests/NetEpollLifetime.cpp.obj:NetEpollLifetime.cpp:(.text+0x1a246): undefined reference to `DnsOverride::LookupOverride(char const*, std::array<unsigned char, 4ull>&)'
collect2.exe: error: ld returned 1 exit status
[11165/12064] Linking CXX executable tests\guest_sce_net_listen_tests.exe
[11166/12064] Linking CXX executable tests\guest_net_ctl_v6_callbacks_tests.exe
[11167/12064] Linking CXX executable tests\guest_net_ctl_aprp_tests.exe
[11168/12064] Linking CXX executable tests\guest_net_ctl_disconnected_tests.exe
[11169/12064] Linking CXX executable tests\guest_net_ctl_info_v6_tests.exe
```

## failure output
```
6076/6822 Test #6092: guest_sleep_wake ..........................................................................................................   Passed    0.12 sec
          Start 6093: guest_sleep_wake_coarse
6077/6822 Test #6093: guest_sleep_wake_coarse ...................................................................................................   Passed    0.03 sec
          Start 6094: guest_clock_pause
6078/6822 Test #6080: guest_getitimer ...........................................................................................................   Passed    1.17 sec
          Start 6095: guest_clock_pause_scaled
6079/6822 Test #6095: guest_clock_pause_scaled ..................................................................................................   Passed    0.19 sec
          Start 6096: guest_nanosleep_long_request
6080/6822 Test #6094: guest_clock_pause .........................................................................................................   Passed    0.20 sec
          Start 6100: guest_pthread_sem
6081/6822 Test #6100: guest_pthread_sem .........................................................................................................   Passed    0.25 sec
          Start 6101: guest_pthread_cancel
6082/6822 Test #6101: guest_pthread_cancel ......................................................................................................   Passed    0.31 sec
          Start 6102: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce
6083/6822 Test #6102: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce ....................................................................   Passed    0.03 sec
          Start 6103: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse
6084/6822 Test #6103: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse .............................................................   Passed    0.01 sec
          Start 6104: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix
6085/6822 Test #6104: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix ..................................................................   Passed    0.03 sec
          Start 6105: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix_coarse
6086/6822 Test #6105: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix_coarse ...........................................................   Passed    0.01 sec
          Start 6106: guest_pthread_cancel_inactive_wait_cleanup_timed_sce
6087/6822 Test #6106: guest_pthread_cancel_inactive_wait_cleanup_timed_sce ......................................................................   Passed    0.03 sec
          Start 6107: guest_pthread_cancel_inactive_wait_cleanup_timed_sce_coarse
6088/6822 Test #6107: guest_pthread_cancel_inactive_wait_cleanup_timed_sce_coarse ...............................................................   Passed    0.01 sec
          Start 6108: guest_pthread_cancel_inactive_wait_cleanup_timed_posix
--
1613/6822 Test #6092: guest_sleep_wake ..........................................................................................................Exit code 0xc0000409***Exception:   0.23 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 523 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 19240
    #0 0x00007ffc6fcb1518 libc.prx+0x41518
    #1 0x00007ffc6fe6e5a1 libc.prx+0x1fe5a1
    #2 0x0000000000a3f7d0
  stack return address candidates:
    [rsp+0x8] 0x00007ffc6fcb1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffc6fcb1710 libc.prx+0x41710
    [rsp+0x38] 0x00007ffc955819a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffc95564ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff775cb37b1 guest_sleep_wake_tests.exe+0x37b1
5232/6822 Test #5247: net_dontwait_blocking_send ................................................................................................***Not Run   0.00 sec
          Start 5248: net_dontwait_blocking_sendto
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Release/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Release/net_blocking_send_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Debug/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Debug/net_blocking_send_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/MinSizeRel/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/MinSizeRel/net_blocking_send_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/RelWithDebInfo/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/RelWithDebInfo/net_blocking_send_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Deployment/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Deployment/net_blocking_send_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Development/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Development/net_blocking_send_tests.exe.exe
Unable to find executable: D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe
5233/6822 Test #5248: net_dontwait_blocking_sendto ..............................................................................................***Not Run   0.00 sec
          Start 5249: net_dontwait_blocking_sendmsg
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/R
```
