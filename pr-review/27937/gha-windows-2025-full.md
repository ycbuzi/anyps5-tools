# #27937 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46244425156
head b4461c9dfc merged into main 1a438c86b8 as b367ef07a9; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 3569s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7447; run 2: 99% tests passed, 2 tests failed out of 7447
failing on main too: none
new failures: guest_memory ngs2_core_render

## failure output
```
6823/7447 Test #6854: guest_memory ..............................................................................................................Exit code 0xc0000409***Exception:   0.43 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 526 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
resident direct mapping bookkeeping: 13.40 MiB per GiB mapped
private usage after unmapping and releasing: +1.30 MiB
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
[memory] flexible memory exhausted: request 0x1bf6c000 with 0xec000 of 0x1c000000 in use
Guest memory check failed at core/libs/tests/GuestMemory.cpp:1136
FATAL: abort() (SIGABRT) on thread 123164
    #0 0x00007ffec56e1f18 libc.prx+0x41f18
    #1 0x00007ffec58d05c1 libc.prx+0x2305c1
    #2 0x00000000013ff680
  stack return address candidates:
    [rsp+0x8] 0x00007ffec56e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffec56e2110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffeea4419a9 ucrtbase.dll+0xc19a9
    [rsp+0x50] 0x00007ffeea392ac0 ucrtbase.dll+0x12ac0
    [rsp+0xb8] 0x00007ffeea424ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff623ae23e8 guest_memory_tests.exe+0x23e8
    [rsp+0x128] 0x00007ff623b0f68d guest_memory_tests.exe+0x2f68d
    [rsp+0x168] 0x00007ffeecd15d26 ntdll.dll+0x15d26
    [rsp+0x328] 0x00007ff623ae176b guest_memory_tests.exe+0x176b
    [rsp+0x338] 0x00007ff623b03818 guest_memory_tests.exe+0x23818
    [rsp+0x368] 0x00007ff623ae13ba guest_memory_tests.exe+0x13ba
    [rsp+0x408] 0x00007ff623ae1080 guest_memory_tests.exe+0x1080
    [rsp+0x448] 0x00007ffeec36dd37 KERNEL32.DLL+0x2dd37
--
   3/7447 Test #6854: guest_memory ..............................................................................................................Exit code 0xc0000409***Exception:   0.45 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 540 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
resident direct mapping bookkeeping: 13.40 MiB per GiB mapped
private usage after unmapping and releasing: +1.31 MiB
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
[memory] flexible memory exhausted: request 0x1bf6c000 with 0xec000 of 0x1c000000 in use
Guest memory check failed at core/libs/tests/GuestMemory.cpp:1136
FATAL: abort() (SIGABRT) on thread 122304
    #0 0x00007ffec5931f18 libc.prx+0x41f18
    #1 0x00007ffec5b205c1 libc.prx+0x2305c1
    #2 0x0000000000e1f550
  stack return address candidates:
5854/7447 Test #5865: ngs2_core_render ..........................................................................................................Exit code 0xc0000409***Exception:   0.66 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 524 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NGS2 check failed at line 161
FATAL: abort() (SIGABRT) on thread 2748
    #0 0x00007ffec56e1f18 libc.prx+0x41f18
    #1 0x00007ffec58d05c1 libc.prx+0x2305c1
    #2 0x00000000009ff250
  stack return address candidates:
    [rsp+0x8] 0x00007ffec56e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffec56e2110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffeea4419a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffeea424ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff7ee2e1d59 ngs2_core_render_tests.exe+0x1d59
    [rsp+0x118] 0x00007ff7ee32a83c ngs2_core_render_tests.exe+0x4a83c
    [rsp+0x178] 0x00007ff7ee2e3b90 ngs2_core_render_tests.exe+0x3b90
    [rsp+0x298] 0x00007ff7ee2e3b90 ngs2_core_render_tests.exe+0x3b90
    [rsp+0x3d8] 0x00007ff7ee3313d6 ngs2_core_render_tests.exe+0x513d6
    [rsp+0x788] 0x00007ffeecd15d26 ntdll.dll+0x15d26
    [rsp+0x818] 0x00007ffeea3943a1 ucrtbase.dll+0x143a1
    [rsp+0x848] 0x00007ffeea3943a1 ucrtbase.dll+0x143a1
    [rsp+0x948] 0x00007ff7ee2e176b ngs2_core_render_tests.exe+0x176b
    [rsp+0x958] 0x00007ff7ee31cd28 ngs2_core_render_tests.exe+0x3cd28
    [rsp+0x988] 0x00007ff7ee2e13ba ngs2_core_render_tests.exe+0x13ba
    [rsp+0xa28] 0x00007ff7ee2e1080 ngs2_core_render_tests.exe+0x1080
    [rsp+0xa68] 0x00007ffeec36dd37 KERNEL32.DLL+0x2dd37
--
   4/7447 Test #5865: ngs2_core_render ..........................................................................................................Exit code 0xc0000409***Exception:   0.77 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 531 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NGS2 check failed at line 161
FATAL: abort() (SIGABRT) on thread 122644
    #0 0x00007ffec5931f18 libc.prx+0x41f18
    #1 0x00007ffec5b205c1 libc.prx+0x2305c1
    #2 0x00000000009ff370
  stack return address candidates:
    [rsp+0x8] 0x00007ffec5932125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffec5932110 libc.prx+0x42110
    [rsp+0x38] 0x00007
```
