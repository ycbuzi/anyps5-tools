# #11176 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47546088820
head 930147eedc merged into main 048bd28f30 as de2bdeac04; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 3380s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7906; run 2: 99% tests passed, 4 tests failed out of 7906
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_select

## failure output
```
7093/7906 Test #7111: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.72 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff7840418e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5128
    #0 0x00007ffb325c2be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb325c2e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffb589f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb5890bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb5890cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7840438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb5b272550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff78404176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff784041da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7840413ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff784041080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb59494f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb5b29edcb ntdll.dll+0x7edcb
  all threads:
  thread 5756 '': rip 0x00007ffb5b2c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a4f808 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb5b22b77f ntdll.dll+0xb77f
      0x00007ffb59494f80 KERNEL32.DLL+0x14f80
      0x00007ffb5b29edcb ntdll.dll+0x7edcb
  thread 2752 '': rip 0x00007ffb5b2c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c4f7c8 rbp 0x0000000000000000
--
   5/7906 Test #7111: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.87 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1130 RunThread] RunThread entry=0x7ff7840418e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 125808
    #0 0x00007ffb37da2be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb37da2e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffb589f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb5890bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb5890cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7840438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb5b272550 ntdll.dll+0x52550
7244/7906 Test #7273: guest_select ..............................................................................................................   Passed    4.05 sec
          Start 7279: guest_recvmsg_memory
7245/7906 Test #7279: guest_recvmsg_memory ......................................................................................................   Passed    0.12 sec
          Start 7280: guest_sendmsg_memory
7246/7906 Test #7280: guest_sendmsg_memory ......................................................................................................   Passed    0.12 sec
          Start 7281: guest_kernel_socket_pair_bounds
7247/7906 Test #7281: guest_kernel_socket_pair_bounds ...........................................................................................   Passed    0.10 sec
          Start 7282: guest_kernel_app_archive_archive
7248/7906 Test #7270: guest_poll ................................................................................................................   Passed    5.57 sec
          Start 7283: guest_kernel_app_archive_plain
7249/7906 Test #7278: guest_socket_pair .........................................................................................................   Passed    0.56 sec
          Start 7284: guest_kernel_app_archive_mmap
7250/7906 Test #7283: guest_kernel_app_archive_plain ............................................................................................   Passed    0.14 sec
          Start 7285: guest_kernel_app_archive_mmap-failure
7251/7906 Test #7282: guest_kernel_app_archive_archive ..........................................................................................   Passed    0.27 sec
          Start 7286: guest_kernel_app_archive_mmap-damaged
7252/7906 Test #7285: guest_kernel_app_archive_mmap-failure .....................................................................................   Passed    0.15 sec
          Start 7287: guest_socket_on_non_socket
7253/7906 Test #7286: guest_kernel_app_archive_mmap-damaged .....................................................................................   Passed    0.14 sec
          Start 7288: guest_kernel_socket_desc
7254/7906 Test #7287: guest_socket_on_non_socket ................................................................................................   Passed    0.14 sec
          Start 7289: guest_kernel_sock_names
7255/7906 Test #7284: guest_kernel_app_archive_mmap .............................................................................................   Passed    0.40 sec
          Start 7290: guest_dup
7256/7906 Test #7289: guest_kernel_sock_names ...................................................................................................   Passed    0.14 sec
          Start 72
```
