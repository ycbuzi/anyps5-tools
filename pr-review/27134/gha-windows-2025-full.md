# #27134 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47288746963
head 7ce15c5533 merged into main 6d99b6a9f2 as 1bf8bf009a; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2306s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7617; run 2: 99% tests passed, 1 tests failed out of 7617
failing on main too: none
new failures: guest_socket_host_write_sceNetRecvmsg_tcp

## failure output
```
5945/7617 Test #5962: guest_socket_host_write_sceNetRecvmsg_tcp .................................................................................***Failed    0.03 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 520 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
read-only receive name fails with EFAULT

          Start 5965: net_empty_stream_recv_peek
5946/7617 Test #5963: net_empty_stream_recv_empty ...............................................................................................   Passed    0.03 sec
          Start 5966: net_empty_stream_recv_nonblocking
5947/7617 Test #5964: net_empty_stream_recv_dontwait ............................................................................................   Passed    0.03 sec
          Start 5967: net_empty_stream_recv_queued
5948/7617 Test #5965: net_empty_stream_recv_peek ................................................................................................   Passed    0.03 sec
          Start 5968: net_empty_stream_recv_nullbuf
5949/7617 Test #5967: net_empty_stream_recv_queued ..............................................................................................   Passed    0.03 sec
          Start 5969: net_empty_stream_recv_errors
5950/7617 Test #5966: net_empty_stream_recv_nonblocking .........................................................................................   Passed    0.04 sec
          Start 5970: net_empty_stream_recv_datagram
5951/7617 Test #5968: net_empty_stream_recv_nullbuf .............................................................................................   Passed    0.03 sec
          Start 5971: net_empty_stream_recvfrom_empty
5952/7617 Test #5970: net_empty_stream_recv_datagram ............................................................................................   Passed    0.03 sec
          Start 5972: net_empty_stream_recvfrom_dontwait
5953/7617 Test #5969: net_empty_stream_recv_errors ..............................................................................................   Passed    0.04 sec
          Start 5973: net_empty_stream_recvfrom_peek
5954/7617 Test #5971: net_empty_stream_recvfrom_empty ...........................................................................................   Passed    0.03 sec
          Start 5974: net_empty_stream_recvfrom_nonblocking
5955/7617 Test #5972: net_empty_stream_recvfrom_dontwait ........................................................................................   Passed    0.03 sec
          Start 5975: net_empty_stream_recvfrom_queued
--
   2/7617 Test #5962: guest_socket_host_write_sceNetRecvmsg_tcp .................................................................................***Failed    0.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 525 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
read-only receive name fails with EFAULT

          Start 4437: guest_ces_wide_module
   3/7617 Test #3330: agc_driver_pm4_replay .....................................................................................................   Passed    0.26 sec
          Start 4433: guest_ces_unicode_module
   4/7617 Test #4433: guest_ces_unicode_module ..................................................................................................   Passed   31.43 sec
          Start 4432: guest_ces_unicode
   5/7617 Test #4437: guest_ces_wide_module .....................................................................................................   Passed   36.47 sec
          Start 6878: guest_pthread_mutex_contention
   6/7617 Test #4436: guest_ces_wide ............................................................................................................   Passed   36.89 sec
```
