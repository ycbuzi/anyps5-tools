# #25477 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head 2b116f96be merged into main b3c7769bc5 as 104524e639; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2470s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7488; run 2: 99% tests passed, 1 tests failed out of 7488
failing on main too: none
new failures: guest_np_manager

## failure output
```
5971/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 529 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 7240
    #0 0x00007ffa1f361f18 libc.prx+0x41f18
    #1 0x00007ffa1f5505c1 libc.prx+0x2305c1
    #2 0x00000000009fe880
  stack return address candidates:
    [rsp+0x8] 0x00007ffa1f362125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa1f362110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffa467d19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffa467b4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff6581c1a9a guest_np_manager_tests.exe+0x1a9a
    [rsp+0x118] 0x00007ff6581c65b1 guest_np_manager_tests.exe+0x65b1
    [rsp+0x758] 0x00007ffa48b4052d ntdll.dll+0x6052d
    [rsp+0x868] 0x00007ffa2a008d5f libwinpthread-1.dll+0x8d5f
    [rsp+0x898] 0x00007ffa48afe604 ntdll.dll+0x1e604
    [rsp+0x958] 0x00007ffa48afe744 ntdll.dll+0x1e744
    [rsp+0x9d0] 0x00007ffa46722ac0 ucrtbase.dll+0x12ac0
    [rsp+0x9e8] 0x00007ffa48afe604 ntdll.dll+0x1e604
    [rsp+0xa28] 0x00007ffa48afe744 ntdll.dll+0x1e744
    [rsp+0xa78] 0x00007ffa48afe604 ntdll.dll+0x1e604
    [rsp+0xaa0] 0x00007ffa46722ac0 ucrtbase.dll+0x12ac0
    [rsp+0xab8] 0x00007ffa48afe604 ntdll.dll+0x1e604
    [rsp+0xad8] 0x00007ffa48afe604 ntdll.dll+0x1e604
--
   2/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 548 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 122300
    #0 0x00007ffa22e01f18 libc.prx+0x41f18
    #1 0x00007ffa22ff05c1 libc.prx+0x2305c1
    #2 0x00000000005fe210
  stack return address candidates:
    [rsp+0x8] 0x00007ffa22e02125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa22e02110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffa467d19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffa467b4ad1 ucrtbase.dll+0xa4ad1
```
