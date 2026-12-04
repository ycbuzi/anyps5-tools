# #24641 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47363437187
head 91d7f46e35 merged into main 7e4db5636e as 56ff0aba61; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1021s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7628; run 2: 99% tests passed, 1 tests failed out of 7628
failing on main too: none
new failures: guest_kernel_clock

## failure output
```
6822/7628 Test #6843: guest_kernel_clock ........................................................................................................Exit code 0xc0000409***Exception:   0.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 3196
    #0 0x00007ff9584c2ba8 libc.prx+0x42ba8
    #1 0x00007ff9586ba5d9 libc.prx+0x23a5d9
    #2 0x00000000009ffac0
  stack return address candidates:
    [rsp+0x8] 0x00007ff9584c2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff9584c2dc0 libc.prx+0x42dc0
    [rsp+0x38] 0x00007ff971d019a9 ucrtbase.dll+0xc19a9
    [rsp+0x48] 0x00007ff971c52ac0 ucrtbase.dll+0x12ac0
    [rsp+0xb0] 0x00007ff971c52ac0 ucrtbase.dll+0x12ac0
    [rsp+0xb8] 0x00007ff971ce4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xc0] 0x00007ff971c52a01 ucrtbase.dll+0x12a01
    [rsp+0xe8] 0x00007ff7fba6364a guest_kernel_clock_tests.exe+0x364a
    [rsp+0x108] 0x00007ff973d88530 KERNEL32.DLL+0x38530
    [rsp+0x328] 0x00007ff7fba6176b guest_kernel_clock_tests.exe+0x176b
    [rsp+0x338] 0x00007ff7fba61a88 guest_kernel_clock_tests.exe+0x1a88
    [rsp+0x368] 0x00007ff7fba613ba guest_kernel_clock_tests.exe+0x13ba
    [rsp+0x408] 0x00007ff7fba61080 guest_kernel_clock_tests.exe+0x1080
    [rsp+0x448] 0x00007ff973d7dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x478] 0x00007ff974b7f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 3076 '': rip 0x00007ff974ca5f04 ntdll.dll+0x165f04 rsp 0x0000000000ecf888 rbp 0x0000000000000000
    stack return address candidates:
--
   2/7628 Test #6843: guest_kernel_clock ........................................................................................................Exit code 0xc0000409***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 526 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 128248
    #0 0x00007ff94d812ba8 libc.prx+0x42ba8
    #1 0x00007ff94da0a5d9 libc.prx+0x23a5d9
    #2 0x0000000000bff540
  stack return address candidates:
    [rsp+0x8] 0x00007ff94d812dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff94d812dc0 libc.prx+0x42dc0
    [rsp+0x38] 0x00007ff971d019a9 ucrtbase.dll+0xc19a9
    [rsp+0x48] 0x00007ff971c52ac0 ucrtbase.dll+0x12ac0
    [rsp+0xb0] 0x00007ff971c52ac0 ucrtbase.dll+0x12ac0
```
