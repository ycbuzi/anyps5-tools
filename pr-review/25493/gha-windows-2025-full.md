# #25493 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head ee7a73bacf merged into main b3c7769bc5 as c085c04e59; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2085s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7488; run 2: 99% tests passed, 1 tests failed out of 7488
failing on main too: none
new failures: guest_np_manager

## failure output
```
5972/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 521 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 6940
    #0 0x00007ff988c31f18 libc.prx+0x41f18
    #1 0x00007ff988e205c1 libc.prx+0x2305c1
    #2 0x00000000005fe950
  stack return address candidates:
    [rsp+0x8] 0x00007ff988c32125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff988c32110 libc.prx+0x42110
    [rsp+0x38] 0x00007ff9b48e19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ff9b48c4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff70c4f1a9a guest_np_manager_tests.exe+0x1a9a
    [rsp+0x118] 0x00007ff70c4f65b1 guest_np_manager_tests.exe+0x65b1
    [rsp+0x658] 0x00007ff9b7604fe7 ntdll.dll+0x24fe7
    [rsp+0x758] 0x00007ff9b764052d ntdll.dll+0x6052d
    [rsp+0x868] 0x00007ff9a76b8d5f libwinpthread-1.dll+0x8d5f
    [rsp+0x898] 0x00007ff9b75fe604 ntdll.dll+0x1e604
    [rsp+0x958] 0x00007ff9b75fe744 ntdll.dll+0x1e744
    [rsp+0x9d0] 0x00007ff9b4832ac0 ucrtbase.dll+0x12ac0
    [rsp+0x9e8] 0x00007ff9b75fe604 ntdll.dll+0x1e604
    [rsp+0xa28] 0x00007ff9b75fe744 ntdll.dll+0x1e744
    [rsp+0xa78] 0x00007ff9b75fe604 ntdll.dll+0x1e604
    [rsp+0xaa0] 0x00007ff9b4832ac0 ucrtbase.dll+0x12ac0
    [rsp+0xab8] 0x00007ff9b75fe604 ntdll.dll+0x1e604
--
   2/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 534 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 127360
    #0 0x00007ff98db21f18 libc.prx+0x41f18
    #1 0x00007ff98dd105c1 libc.prx+0x2305c1
    #2 0x00000000007fe350
  stack return address candidates:
    [rsp+0x8] 0x00007ff98db22125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff98db22110 libc.prx+0x42110
    [rsp+0x38] 0x00007ff9b48e19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ff9b48c4ad1 ucrtbase.dll+0xa4ad1
```
