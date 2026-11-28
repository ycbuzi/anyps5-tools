# #23477 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45308421386
head 3fc75c051f merged into main 600c76eed8 as dc0b71b22c; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1161s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6826; run 2: 99% tests passed, 1 tests failed out of 6826
failing on main too: none
new failures: guest_net_dns_info

## failure output
```
5248/6826 Test #5261: guest_net_dns_info ........................................................................................................Exit code 0xc0000409***Exception:   0.17 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 535 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 5360
    #0 0x00007ffe05801518 libc.prx+0x41518
    #1 0x00007ffe059be5a1 libc.prx+0x1fe5a1
    #2 0x00000000005ff580
  stack return address candidates:
    [rsp+0x8] 0x00007ffe05801725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffe05801710 libc.prx+0x41710
    [rsp+0x38] 0x00007ffe2c3519a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffe2c334ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff672de3b3f guest_net_dns_info_tests.exe+0x3b3f
    [rsp+0x1e8] 0x00007ff672de3c38 guest_net_dns_info_tests.exe+0x3c38
    [rsp+0x298] 0x00007ffe2c2a43a1 ucrtbase.dll+0x143a1
    [rsp+0x398] 0x00007ff672de176b guest_net_dns_info_tests.exe+0x176b
    [rsp+0x3a8] 0x00007ff672de2018 guest_net_dns_info_tests.exe+0x2018
    [rsp+0x3d8] 0x00007ff672de13ba guest_net_dns_info_tests.exe+0x13ba
    [rsp+0x478] 0x00007ff672de1080 guest_net_dns_info_tests.exe+0x1080
    [rsp+0x4b8] 0x00007ffe2d26dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x4e8] 0x00007ffe2ec7f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 5288 '': rip 0x00007ffe2eda5f04 ntdll.dll+0x165f04 rsp 0x0000000000a2fa98 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffe2ecc4945 ntdll.dll+0x84945
      0x00007ffe2d26dd37 KERNEL32.DLL+0x2dd37
--
   2/6826 Test #5261: guest_net_dns_info ........................................................................................................Exit code 0xc0000409***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 540 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 69192
    #0 0x00007ffe04831518 libc.prx+0x41518
    #1 0x00007ffe049ee5a1 libc.prx+0x1fe5a1
    #2 0x0000000000dff7f0
  stack return address candidates:
    [rsp+0x8] 0x00007ffe04831725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffe04831710 libc.prx+0x41710
    [rsp+0x38] 0x00007ffe2c3519a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffe2c334ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff672de3b3f guest_net_dns_info_tests.exe+0x3b3f
```
