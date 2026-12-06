# #29248 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47657433409
head 3c6e7a118c merged into main 18c21ba60f as 7581678a0b; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 3537s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8028; run 2: 99% tests passed, 1 tests failed out of 8028
failing on main too: none
new failures: guest_cpu_time_clocks

## failure output
```
7206/8028 Test #7227: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.45 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff6998718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2104
    #0 0x00007ffc557537c8 libc.prx+0x437c8
  stack return address candidates:
    [rsp+0x8] 0x00007ffc55753a57 libc.prx+0x43a57
    [rsp+0x18] 0x00007ffc7953b82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffc7953bb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffc7953cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff6998738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x118] 0x00007ffc7bdd2550 ntdll.dll+0x52550
    [rsp+0x298] 0x00007ff69987176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x2a8] 0x00007ff699871da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2d8] 0x00007ff6998713ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x378] 0x00007ff699871080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3b8] 0x00007ffc7abe4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3e8] 0x00007ffc7bdfedcb ntdll.dll+0x7edcb
  all threads:
  thread 4648 '': rip 0x00007ffc7be23ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000eaf5e8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc7bd8b77f ntdll.dll+0xb77f
      0x00007ffc7abe4f80 KERNEL32.DLL+0x14f80
      0x00007ffc7bdfedcb ntdll.dll+0x7edcb
  thread 2244 '': rip 0x00007ffc7be23ec4 ntdll.dll+0xa3ec4 rsp 0x00000000010af748 rbp 0x0000000000000000
--
   3/8028 Test #7227: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 504 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1137 RunThread] RunThread entry=0x7ff6998718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 126008
    #0 0x00007ffc558337c8 libc.prx+0x437c8
  stack return address candidates:
    [rsp+0x8] 0x00007ffc55833a57 libc.prx+0x43a57
    [rsp+0x18] 0x00007ffc7953b82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffc7953bb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffc7953cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff6998738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x118] 0x00007ffc7bdd2550 ntdll.dll+0x52550
```
