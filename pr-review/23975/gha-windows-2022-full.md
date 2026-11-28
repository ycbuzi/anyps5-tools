# #23975 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45288594732
head c56bb686e9 merged into main 4119b501a1 as edca84f4bd; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 1 in 1031s, failed targets 2; run 1: 99% tests passed, 14 tests failed out of 6822; run 2: 99% tests passed, 14 tests failed out of 6822
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks net_dontwait_blocking_send net_dontwait_blocking_sendmsg net_dontwait_blocking_sendto net_epoll_lifetime_abort net_epoll_lifetime_close net_epoll_lifetime_control net_epoll_lifetime_delete net_epoll_lifetime_destroy net_epoll_lifetime_modify net_epoll_lifetime_replace net_epoll_lifetime_reuse

## build errors
```
FAILED: [code=1] tests/net_blocking_send_tests.exe 
C:\Windows\system32\cmd.exe /C "cd . && C:\winlibs\mingw64\bin\g++.exe -O3 -DNDEBUG -Wl,--wrap=main -Wl,--disable-high-entropy-va CMakeFiles/anyps5_windows_test_exit.dir/cmake/WindowsTestExit.cpp.obj CMakeFiles/anyps5_windows_test_manifest.dir/cmake/WindowsManifest.rc.obj core/libs/prx/libSceNet/CMakeFiles/net_blocking_send_tests.dir/__/__/tests/NetBlockingSend.cpp.obj -o tests\net_blocking_send_tests.exe -Wl,--out-implib,core\libs\prx\libSceNet\libnet_blocking_send_tests.dll.a -Wl,--major-image-version,0,--minor-image-version,0  core/libs/libs/implib/liblibSceNetCtl.dll.a  -lws2_32  -liphlpapi  core/libs/libs/implib/liblibkernel.dll.a  core/libs/libs/implib/liblibc.dll.a  -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32 && C:\Windows\system32\cmd.exe /C "cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceNet && C:\winlibs\mingw64\bin\cmake.exe -DDEST_DIR=D:/a/AnyPS5/AnyPS5/build/tests -P D:/a/AnyPS5/AnyPS5/cmake/CopyRuntimeFiles.cmake D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libSceNetCtl.prx D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libkernel.prx D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libc.prx D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe && cd /D D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libSceNet && C:\winlibs\mingw64\bin\objcopy.exe --rename-section .eh_frame=.ehfram --rename-section .eh_fram=.ehfram D:/a/AnyPS5/AnyPS5/build/tests/net_blocking_send_tests.exe""
C:/winlibs/mingw64/bin/../lib/gcc/x86_64-w64-mingw32/15.2.0/../../../../x86_64-w64-mingw32/bin/ld.exe: core/libs/prx/libSceNet/CMakeFiles/net_blocking_send_tests.dir/__/__/tests/NetBlockingSend.cpp.obj:NetBlockingSend.cpp:(.text+0x25906): undefined reference to `DnsOverride::LookupOverride(char const*, std::array<unsigned char, 4ull>&)'
collect2.exe: error: ld returned 1 exit status
[11148/12064] Linking CXX executable tests\guest_sce_net_linger_tests.exe
[11149/12064] Linking CXX executable tests\guest_net_keepalive_tests.exe
[11150/12064] Linking CXX executable tests\guest_net_dns_info_tests.exe
[11151/12064] Linking CXX executable tests\guest_net_kernel_forwards_tests.exe
[11152/12064] Linking CXX executable tests\guest_datagram_receive_tests.exe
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
6070/6822 Test #6081: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.57 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6b37018e0 arg=0000000000000000 self=000000000081c060
FATAL: abort() (SIGABRT) on thread 4588
    #0 0x00007ffff9ed1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffff9ed1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff81e16402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff81e50bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff81e50cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6b37038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff820bb2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6b370176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6b3701da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6b37013ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6b3701080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff81f624f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff820bdedcb ntdll.dll+0x7edcb
    [rsp+0x1580] 0x00007ff820bb3450 ntdll.dll+0x53450
    [rsp+0x15e0] 0x00007ff820b6314e ntdll.dll+0x314e
    [rsp+0x16f0] 0x00007ff820b66cb0 ntdll.dll+0x6cb0
    [rsp+0x17e8] 0x00007ff820bc6cd0 ntdll.dll+0x66cd0
    [rsp+0x1860] 0x00007ff820bc6cd0 ntdll.dll+0x66cd0
    [rsp+0x18a0] 0x00007ff820b680b4 ntdll.dll+0x80b4
    [rsp+0x19b0] 0x00007ff820c61780 ntdll.dll+0x101780
--
  16/6822 Test #6081: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6b37018e0 arg=0000000000000000 self=0000000000f12e10
FATAL: abort() (SIGABRT) on thread 72992
    #0 0x00007ffff9ed1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffff9ed1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff81e16402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff81e50bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff81e50cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6b37038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff820bb2550 ntdll.dll+0x52550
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
D:/a/AnyPS5/AnyPS5/build/tests/Release/net_blocking_send_tests.exe
--
   1/6822 Test #5247: net_dontwait_blocking_send ................................................................................................***Not Run   0.00 sec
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
```
