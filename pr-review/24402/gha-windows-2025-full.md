# #24402 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47129453188
head b2188fa8af merged into main c1593e4e1d as c62a6e5435; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 4603s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7534; run 2: 99% tests passed, 1 tests failed out of 7534
failing on main too: none
new failures: guest_icu_display_keyword_value

## failure output
```
4767/7534 Test #4786: guest_icu_display_keyword_value ...........................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 520 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
uloc_getDisplayKeywordValue check failed at line 106
FATAL: abort() (SIGABRT) on thread 7620
    #0 0x00007ffd7dec2398 libc.prx+0x42398
    #1 0x00007ffd7e0b55e1 libc.prx+0x2355e1
    #2 0x00000000007ff4a0
  stack return address candidates:
    [rsp+0x8] 0x00007ffd7dec25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffd7dec2590 libc.prx+0x42590
    [rsp+0x38] 0x00007ffda11e19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffda11c4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff732ab181b guest_icu_display_keyword_value_tests.exe+0x181b
    [rsp+0x128] 0x00007ff732ab19b3 guest_icu_display_keyword_value_tests.exe+0x19b3
    [rsp+0x258] 0x00007ff732ab1e49 guest_icu_display_keyword_value_tests.exe+0x1e49
    [rsp+0x2b8] 0x00007ff732ab2cbf guest_icu_display_keyword_value_tests.exe+0x2cbf
    [rsp+0x3d8] 0x00007ff732b1ef1c guest_icu_display_keyword_value_tests.exe+0x6ef1c
    [rsp+0x658] 0x00007ff732ab176b guest_icu_display_keyword_value_tests.exe+0x176b
    [rsp+0x668] 0x00007ff732b14248 guest_icu_display_keyword_value_tests.exe+0x64248
    [rsp+0x698] 0x00007ff732ab13ba guest_icu_display_keyword_value_tests.exe+0x13ba
    [rsp+0x738] 0x00007ff732ab1080 guest_icu_display_keyword_value_tests.exe+0x1080
    [rsp+0x778] 0x00007ffda26edd37 KERNEL32.DLL+0x2dd37
    [rsp+0x7a8] 0x00007ffda3a1f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 1608 '': rip 0x00007ffda3b45f04 ntdll.dll+0x165f04 rsp 0x0000000000d4fb48 rbp 0x0000000000000000
--
   2/7534 Test #4786: guest_icu_display_keyword_value ...........................................................................................Exit code 0xc0000409***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 532 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
uloc_getDisplayKeywordValue check failed at line 106
FATAL: abort() (SIGABRT) on thread 1348
    #0 0x00007ffd7dec2398 libc.prx+0x42398
    #1 0x00007ffd7e0b55e1 libc.prx+0x2355e1
    #2 0x00000000011ff3e0
  stack return address candidates:
    [rsp+0x8] 0x00007ffd7dec25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffd7dec2590 libc.prx+0x42590
    [rsp+0x38] 0x00007ffda11e19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffda11c4ad1 ucrtbase.dll+0xa4ad1
```
