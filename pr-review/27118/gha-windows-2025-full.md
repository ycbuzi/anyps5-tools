# #27118 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45549817725
head 2076d89eef merged into main a39b73ebe0 as 1c0c6f2f99; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1714s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6972; run 2: 99% tests passed, 1 tests failed out of 6972
failing on main too: none
new failures: guest_json_string_text

## failure output
```
4608/6972 Test #4616: guest_json_string_text ....................................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 553 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[libc] unhandled exception 'St13runtime_error' thrown from 00007ffd6f0efcee
terminate called after throwing an instance of 'std::runtime_error'
  what():  FindText not implemented
FATAL: abort() (SIGABRT) on thread 9576
    #0 0x00007ffd6ef71c98 libc.prx+0x41c98
    #1 0x00007ffd6f13c5c1 libc.prx+0x20c5c1
    #2 0x000000000123f590
  stack return address candidates:
    [rsp+0x8] 0x00007ffd6ef71ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffd6ef71e90 libc.prx+0x41e90
    [rsp+0x38] 0x00007ffd9cc519a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ffd6f0efcee libc.prx+0x1bfcee
    [rsp+0xb8] 0x00007ffd9cc34ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe0] 0x00007ffd6f0efcee libc.prx+0x1bfcee
    [rsp+0xe8] 0x00007ffd6f0512f2 libc.prx+0x1212f2
    [rsp+0x138] 0x00007ffd6f0512b0 libc.prx+0x1212b0
    [rsp+0x148] 0x00007ffd6f04ad9c libc.prx+0x11ad9c
    [rsp+0x150] 0x00007ffd6f0efcee libc.prx+0x1bfcee
    [rsp+0x168] 0x00007ffd6f0efcee libc.prx+0x1bfcee
    [rsp+0x178] 0x00007ffd6f05bd03 libc.prx+0x12bd03
    [rsp+0x190] 0x00007ffd6f0efcee libc.prx+0x1bfcee
    [rsp+0x278] 0x00007ffd6f05d12e libc.prx+0x12d12e
    [rsp+0x2a8] 0x00007ffd6f0efcee libc.prx+0x1bfcee
--
   2/6972 Test #4616: guest_json_string_text ....................................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 561 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[libc] unhandled exception 'St13runtime_error' thrown from 00007ffd6f0efcee
terminate called after throwing an instance of 'std::runtime_error'
  what():  FindText not implemented
FATAL: abort() (SIGABRT) on thread 70124
    #0 0x00007ffd6ef71c98 libc.prx+0x41c98
    #1 0x00007ffd6f13c5c1 libc.prx+0x20c5c1
    #2 0x000000000081f6e0
  stack return address candidates:
    [rsp+0x8] 0x00007ffd6ef71ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffd6ef71e90 libc.prx+0x41e90
```
