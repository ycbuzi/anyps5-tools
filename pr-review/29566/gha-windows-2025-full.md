# #29566 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47848930759
head f371cf9256 merged into main 31a0bcaeac as 14d1df531c; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3863s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 8139; run 2: 99% tests passed, 3 tests failed out of 8139
failing on main too: none
new failures: guest_copy_out_arena_windows guest_http2_guest_pointers guest_np_common_state_predicates

## failure output
```
1916/8139 Test #1911: guest_copy_out_arena_windows ..............................................................................................Exit code 0xc0000409***Exception:   0.12 sec
guest copy-out arena check failed at line 54
FATAL: abort() (SIGABRT) on thread 8180
    #0 0x00007ff89c2c37e8 libc.prx+0x437e8
    #1 0x00007ff89c4d55d9 libc.prx+0x2555d9
    #2 0x0000000000dff9d0
  stack return address candidates:
    [rsp+0x8] 0x00007ff89c2c3a72 libc.prx+0x43a72
    [rsp+0x10] 0x00007ff8c5ed8501 KERNEL32.DLL+0x38501
    [rsp+0x18] 0x00007ff8c4e332d6 ucrtbase.dll+0x832d6
    [rsp+0x30] 0x00007ff8c5ed8501 KERNEL32.DLL+0x38501
    [rsp+0x48] 0x00007ff8c4e719a9 ucrtbase.dll+0xc19a9
    [rsp+0xb0] 0x00007ff8c5ed8530 KERNEL32.DLL+0x38530
    [rsp+0xc8] 0x00007ff8c4e54ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff6092c1809 guest_copy_out_arena_windows_tests.exe+0x1809
    [rsp+0x128] 0x00007ff6092c975d guest_copy_out_arena_windows_tests.exe+0x975d
    [rsp+0x158] 0x00007ff8c4dc2ac0 ucrtbase.dll+0x12ac0
    [rsp+0x248] 0x00007ff6092c176b guest_copy_out_arena_windows_tests.exe+0x176b
    [rsp+0x258] 0x00007ff6092c1988 guest_copy_out_arena_windows_tests.exe+0x1988
    [rsp+0x288] 0x00007ff6092c13ba guest_copy_out_arena_windows_tests.exe+0x13ba
    [rsp+0x328] 0x00007ff6092c1080 guest_copy_out_arena_windows_tests.exe+0x1080
    [rsp+0x368] 0x00007ff8c5ecdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x398] 0x00007ff8c7abf2bc ntdll.dll+0x3f2bc
  all threads:
  thread 8040 '': rip 0x00007ff8c7be5f04 ntdll.dll+0x165f04 rsp 0x000000000129f4c8 rbp 0x0000000000000000
    stack return address candidates:
--
   3/8139 Test #1911: guest_copy_out_arena_windows ..............................................................................................Exit code 0xc0000409***Exception:   0.15 sec
guest copy-out arena check failed at line 54
FATAL: abort() (SIGABRT) on thread 132224
    #0 0x00007ff89c2c37e8 libc.prx+0x437e8
    #1 0x00007ff89c4d55d9 libc.prx+0x2555d9
    #2 0x0000000000fff940
  stack return address candidates:
    [rsp+0x8] 0x00007ff89c2c3a72 libc.prx+0x43a72
    [rsp+0x10] 0x00007ff8c5ed8501 KERNEL32.DLL+0x38501
    [rsp+0x18] 0x00007ff8c4e332d6 ucrtbase.dll+0x832d6
    [rsp+0x30] 0x00007ff8c5ed8501 KERNEL32.DLL+0x38501
    [rsp+0x48] 0x00007ff8c4e719a9 ucrtbase.dll+0xc19a9
    [rsp+0xb0] 0x00007ff8c5ed8530 KERNEL32.DLL+0x38530
5172/8139 Test #5178: guest_http2_guest_pointers ................................................................................................Exit code 0xc0000409***Exception:   2.39 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 523 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
HTTP2 guest pointer check failed at line 578
FATAL: abort() (SIGABRT) on thread 6412
    #0 0x00007ff89c2c37e8 libc.prx+0x437e8
    #1 0x00007ff89c4d55d9 libc.prx+0x2555d9
    #2 0x0000000000fff1c0
  stack return address candidates:
    [rsp+0x8] 0x00007ff89c2c3a72 libc.prx+0x43a72
    [rsp+0x18] 0x00007ff8c4e332d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007ff8c4e719a9 ucrtbase.dll+0xc19a9
    [rsp+0xc8] 0x00007ff8c4e54ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff7c4cb1849 guest_http2_guest_pointer_tests.exe+0x1849
    [rsp+0x120] 0x00007ff8c4dc2ac0 ucrtbase.dll+0x12ac0
    [rsp+0x128] 0x00007ff7c4cc2b73 guest_http2_guest_pointer_tests.exe+0x12b73
    [rsp+0x130] 0x00007ff8c4dc2ac0 ucrtbase.dll+0x12ac0
    [rsp+0x518] 0x00007ff7c4cb176b guest_http2_guest_pointer_tests.exe+0x176b
    [rsp+0x528] 0x00007ff7c4cb7d48 guest_http2_guest_pointer_tests.exe+0x7d48
    [rsp+0x558] 0x00007ff7c4cb13ba guest_http2_guest_pointer_tests.exe+0x13ba
    [rsp+0x5f8] 0x00007ff7c4cb1080 guest_http2_guest_pointer_tests.exe+0x1080
    [rsp+0x638] 0x00007ff8c5ecdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x668] 0x00007ff8c7abf2bc ntdll.dll+0x3f2bc
  all threads:
  thread 5532 '': rip 0x00007ff8c7be5f04 ntdll.dll+0x165f04 rsp 0x00000000014dfa78 rbp 0x0000000000000000
--
   5/8139 Test #5178: guest_http2_guest_pointers ................................................................................................Exit code 0xc0000409***Exception:   2.38 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 535 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
HTTP2 guest pointer check failed at line 578
FATAL: abort() (SIGABRT) on thread 132228
    #0 0x00007ff89c2c37e8 libc.prx+0x437e8
    #1 0x00007ff89c4d55d9 libc.prx+0x2555d9
    #2 0x00000000005ff490
  stack return address candidates:
    [rsp+0x8] 0x00007ff89c2c3a72 libc.prx+0x43a72
    [rsp+0x18] 0x00007ff8c4e332d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007ff8c4e719a9 ucrtbase.dll+0xc19a9
6557/8139 Test #6577: guest_np_common_state_predicates ..........................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 523 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFET
```
