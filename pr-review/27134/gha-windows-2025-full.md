# #27134 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45567747918
head d7092a33fb merged into main bdd2c6fa94 as 7888681d1c; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 3043s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6978; run 2: 99% tests passed, 3 tests failed out of 6978
failing on main too: none
new failures: guest_net_recvmsg_name_faults guest_sce_net guest_socket_host_write_sceNetRecvmsg_tcp

## failure output
```
5419/6978 Test #5431: guest_net_recvmsg_name_faults .............................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 539 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
guest_sce_net check failed at line 1549, sceNet errno 14
FATAL: abort() (SIGABRT) on thread 8884
    #0 0x00007ffd0e6f1c98 libc.prx+0x41c98
    #1 0x00007ffd0e8bf5c1 libc.prx+0x20f5c1
    #2 0x0000000000c1da10
  stack return address candidates:
    [rsp+0x8] 0x00007ffd0e6f1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffd0e6f1e90 libc.prx+0x41e90
    [rsp+0x38] 0x00007ffd45de19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffd45dc4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff671c526de guest_sce_net_tests.exe+0x26de
    [rsp+0x1c8] 0x00007ff671c5c729 guest_sce_net_tests.exe+0xc729
    [rsp+0x3b8] 0x00007ff671c86897 guest_sce_net_tests.exe+0x36897
    [rsp+0x3f8] 0x00007ffd48589423 ntdll.dll+0x129423
    [rsp+0x428] 0x00007ffd485893d9 ntdll.dll+0x1293d9
    [rsp+0x6a8] 0x00007ffd48588aa7 ntdll.dll+0x128aa7
    [rsp+0x6d8] 0x00007ffd48588995 ntdll.dll+0x128995
    [rsp+0x998] 0x00007ffd48582578 ntdll.dll+0x122578
    [rsp+0x9b8] 0x00007ffd4846d8c9 ntdll.dll+0xd8c9
    [rsp+0x9d8] 0x00007ffd4846dafb ntdll.dll+0xdafb
    [rsp+0xa08] 0x00007ffd48582501 ntdll.dll+0x122501
    [rsp+0xa48] 0x00007ffd4846d640 ntdll.dll+0xd640
    [rsp+0xa78] 0x00007ffd457498dc KERNELBASE.dll+0x598dc
--
   3/6978 Test #5431: guest_net_recvmsg_name_faults .............................................................................................Exit code 0xc0000409***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 532 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
guest_sce_net check failed at line 1549, sceNet errno 14
FATAL: abort() (SIGABRT) on thread 72172
    #0 0x00007ffd0e4a1c98 libc.prx+0x41c98
    #1 0x00007ffd0e66f5c1 libc.prx+0x20f5c1
    #2 0x00000000013fd9e0
  stack return address candidates:
    [rsp+0x8] 0x00007ffd0e4a1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffd0e4a1e90 libc.prx+0x41e90
    [rsp+0x38] 0x00007ffd45de19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffd45dc4ad1 ucrtbase.dll+0xa4ad1
5455/6978 Test #5429: guest_sce_net .............................................................................................................Exit code 0xc0000409***Exception:   2.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 536 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[SOFT-NET] sceNetResolverStartNtoa -> host DNS lookup failed
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
Accepted IPv4 mode=0 SO_NBIO=0 F_GETFL=2
Accepted IPv4 mode=1 SO_NBIO=1 F_GETFL=6
Accepted IPv6 mode=0 SO_NBIO=0 F_GETFL=2
Accepted IPv6 mode=1 SO_NBIO=1 F_GETFL=6
[src/Open.cpp:407 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:407 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
guest_sce_net check failed at line 1549, sceNet errno 14
FATAL: abort() (SIGABRT) on thread 1096
    #0 0x00007ffd0e6f1c98 libc.prx+0x41c98
    #1 0x00007ffd0e8bf5c1 libc.prx+0x20f5c1
    #2 0x000000000063dcb0
  stack return address candidates:
    [rsp+0x8] 0x00007ffd0e6f1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffd0e6f1e90 libc.prx+0x41e90
    [rsp+0x38] 0x00007ffd45de19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffd45dc4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff671c526de guest_sce_net_tests.exe+0x26de
    [rsp+0x1c8] 0x00007ff671c5c729 guest_sce_net_tests.exe+0xc729
    [rsp+0x3b8] 0x00007ff671c83826 guest_sce_net_tests.exe+0x33826
    [rsp+0x3f8] 0x00007ffd48589423 ntdll.dll+0x129423
    [rsp+0x480] 0x00007ffd45d32ac0 ucrtbase.dll+0x12ac0
--
   5/6978 Test #5429: guest_sce_net .............................................................................................................Exit code 0xc0000409***Exception:   2.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 538 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[SOFT-NET] sceNetResolverStartNtoa -> host DNS lookup failed
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
Accepted IPv4 mode=0 SO_NBIO=0 F_GETFL=2
Accepted IPv4 mode=1 SO_NBIO=1 F_GETFL=6
Accepted IPv6 mode=0 SO_NBIO=0 F_GETFL=2
Accepted IPv6 mode=1 SO_NBIO=1 F_GETFL=6
[src/Open.cpp:407 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
[src/Open.cpp:407 sceKernelOpen] path=/dev/urandom flags=0x0 nativeFlags=0x8000 mode=00
guest_sce_net check failed at line 1549, sceNet errno 14
FATAL: abort() (SIGABRT) on thread
```
