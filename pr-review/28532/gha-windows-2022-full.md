# #28532 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46680371785
head 6e98ef37a8 merged into main 4a7fd1c405 as ee0fa00723; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 710s, failed targets 0; run 1: 99% tests passed, 10 tests failed out of 7497; run 2: 99% tests passed, 11 tests failed out of 7497
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_libressl3_ecdsa_sig guest_libressl3_rsa_getters guest_libressl_bio_patched guest_libressl_cmac_patched guest_libressl_protocol_nid net_ipv6only_patched net_reuseport_patched patched_libraries

## failure output
```
6690/7497 Test #6711: guest_cpu_time_clocks .....................................................................................................   Passed    0.96 sec
          Start 6712: guest_usleep
6691/7497 Test #6710: guest_getitimer ...........................................................................................................   Passed    1.67 sec
          Start 6713: guest_freebsd_clocks
6692/7497 Test #6698: guest_pthread_final_release_race ..........................................................................................   Passed    5.30 sec
          Start 6714: guest_kernel_convert_time
6693/7497 Test #6712: guest_usleep ..............................................................................................................   Passed    0.82 sec
          Start 6715: guest_kernel_sys_time
6694/7497 Test #6714: guest_kernel_convert_time .................................................................................................   Passed    0.19 sec
          Start 6716: guest_kernel_gettimeofday
6695/7497 Test #6713: guest_freebsd_clocks ......................................................................................................   Passed    0.84 sec
          Start 6717: guest_thread_cpu_clock
6696/7497 Test #6715: guest_kernel_sys_time .....................................................................................................   Passed    0.33 sec
          Start 6718: guest_kernel_clock
6697/7497 Test #6716: guest_kernel_gettimeofday .................................................................................................   Passed    0.70 sec
          Start 6719: guest_socket_descriptor_flags
6698/7497 Test #6719: guest_socket_descriptor_flags .............................................................................................   Passed    0.34 sec
          Start 6720: guest_nanosleep
6699/7497 Test #6718: guest_kernel_clock ........................................................................................................   Passed    0.89 sec
          Start 6721: guest_nanosleep_timer_self_test
6700/7497 Test #6655: guest_sandbox_certificate_race ............................................................................................   Passed   18.18 sec
          Start 6722: guest_sleep_wake
6701/7497 Test #6720: guest_nanosleep ...........................................................................................................   Passed    0.30 sec
          Start 6723: guest_sleep_wake_coarse
6702/7497 Test #6723: guest_sleep_wake_coarse ...................................................................................................   Passed    0.16 sec
          Start 6724: windows_nested_wakeable_sleep
--
 669/7497 Test #6711: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.87 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7910d18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 40556
    #0 0x00007ffb34831f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb34832125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb636b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb63dabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb63dacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7910d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb66012550 ntdll.dll+0x52550
5329/7497 Test #5345: guest_libressl3_ecdsa_sig .................................................................................................Exit code 0xc0000409***Exception:   0.34 sec
LibreSSL3 ECDSA signature getter check failed at line 65
FATAL: abort() (SIGABRT) on thread 4552
    #0 0x00007ffb34dc1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb34dc2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb636b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb63dabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb63dacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6fc05181b guest_libressl3_ecdsa_sig_tests.exe+0x181b
    [rsp+0x128] 0x00007ff6fc059d09 guest_libressl3_ecdsa_sig_tests.exe+0x9d09
    [rsp+0x198] 0x00007ffb65fda8c1 ntdll.dll+0x1a8c1
    [rsp+0x1c8] 0x00007ffb66012550 ntdll.dll+0x52550
    [rsp+0x2c8] 0x00007ff6fc05176b guest_libressl3_ecdsa_sig_tests.exe+0x176b
    [rsp+0x2d8] 0x00007ff6fc051a18 guest_libressl3_ecdsa_sig_tests.exe+0x1a18
    [rsp+0x308] 0x00007ff6fc0513ba guest_libressl3_ecdsa_sig_tests.exe+0x13ba
    [rsp+0x3a8] 0x00007ff6fc051080 guest_libressl3_ecdsa_sig_tests.exe+0x1080
    [rsp+0x3e8] 0x00007ffb65d64f80 KERNEL32.DLL+0x14f80
    [rsp+0x418] 0x00007ffb6603edcb ntdll.dll+0x7edcb
  all threads:
  thread 6504 '': rip 0x00007ffb66063ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e8fc38 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb65fcb77f ntdll.dll+0xb77f
      0x00007ffb65d64f80 KERNEL32.DLL+0x14f80
      0x00007ffb6603edcb ntdll.dll+0x7edcb
  thread 7660 '': rip 0x00007ffb66063ec4 ntdll.dll+0xa3ec4 rsp 0x000000fc0020f938 rbp 0x0000000000000000
--
   5/7497 Test #5345: guest_libressl3_ecdsa_sig .................................................................................................Exit code 0xc0000409***Exception:   0.23 sec
LibreSSL3 ECDSA signature getter check failed at line 65
FATAL: abort() (SIGABRT) on thread 122496
    #0 0x00007ffb35011f18 libc.prx+0x41f18
  stack return address candidates:
    [r
```
