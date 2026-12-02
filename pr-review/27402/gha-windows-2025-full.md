# #27402 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46837789798
head c220f53914 merged into main fc294cbbb5 as fa96d9a2fb; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 817s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7498; run 2: 99% tests passed, 1 tests failed out of 7498
failing on main too: none
new failures: nkwebkit_resourcerequest

## failure output
```
5663/7498 Test #5675: nkwebkit_resourcerequest ..................................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 531 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
ResourceRequestBase check failed at line 363
FATAL: abort() (SIGABRT) on thread 9076
    #0 0x00007ffbb2931f18 libc.prx+0x41f18
    #1 0x00007ffbb2b205c1 libc.prx+0x2305c1
    #2 0x00000000005ff710
  stack return address candidates:
    [rsp+0x8] 0x00007ffbb2932125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffbb2932110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffbd23119a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffbd22f4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff78f9618d9 nkwebkit_resourcerequest_tests.exe+0x18d9
    [rsp+0x118] 0x00007ff78f9619af nkwebkit_resourcerequest_tests.exe+0x19af
    [rsp+0x148] 0x00007ff78f96ac1a nkwebkit_resourcerequest_tests.exe+0xac1a
    [rsp+0x1d8] 0x00007ff78f96246f nkwebkit_resourcerequest_tests.exe+0x246f
    [rsp+0x448] 0x00007ff78f96b135 nkwebkit_resourcerequest_tests.exe+0xb135
    [rsp+0x5f8] 0x00007ff78f96176b nkwebkit_resourcerequest_tests.exe+0x176b
    [rsp+0x608] 0x00007ff78f963328 nkwebkit_resourcerequest_tests.exe+0x3328
    [rsp+0x638] 0x00007ff78f9613ba nkwebkit_resourcerequest_tests.exe+0x13ba
    [rsp+0x6d8] 0x00007ff78f961080 nkwebkit_resourcerequest_tests.exe+0x1080
    [rsp+0x718] 0x00007ffbd384dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x748] 0x00007ffbd487f2bc ntdll.dll+0x3f2bc
    [rsp+0x2250] 0x00007ffbd4953220 ntdll.dll+0x113220
    [rsp+0x22b0] 0x00007ffbd4937731 ntdll.dll+0xf7731
--
   2/7498 Test #5675: nkwebkit_resourcerequest ..................................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 543 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
ResourceRequestBase check failed at line 363
FATAL: abort() (SIGABRT) on thread 129632
    #0 0x00007ffba90d1f18 libc.prx+0x41f18
    #1 0x00007ffba92c05c1 libc.prx+0x2305c1
    #2 0x0000000000bff080
  stack return address candidates:
    [rsp+0x8] 0x00007ffba90d2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffba90d2110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffbd23119a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffbd22f4ad1 ucrtbase.dll+0xa4ad1
```
