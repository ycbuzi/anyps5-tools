# #23953 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46901578171
head dc9555bb4e merged into main fc294cbbb5 as 8204227dc4; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 452s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7498; run 2: 99% tests passed, 1 tests failed out of 7498
failing on main too: none
new failures: guest_kernel_sched_priority_affinity_bounds

## failure output
```
7033/7498 Test #7058: guest_kernel_sched_priority_affinity_bounds ...............................................................................Exit code 0xc0000409***Exception:   0.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 525 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
Require failed at line 63
FATAL: abort() (SIGABRT) on thread 7304
    #0 0x00007ffbec921f18 libc.prx+0x41f18
    #1 0x00007ffbecb105c1 libc.prx+0x2305c1
    #2 0x00000000013ff800
  stack return address candidates:
    [rsp+0x8] 0x00007ffbec922125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffbec922110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffc063b19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffc06394ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff7a0a4181b guest_kernel_sched_priority_affinity_bounds_tests.exe+0x181b
    [rsp+0x128] 0x00007ff7a0a495a8 guest_kernel_sched_priority_affinity_bounds_tests.exe+0x95a8
    [rsp+0x1b8] 0x00007ffc063043a1 ucrtbase.dll+0x143a1
    [rsp+0x2b8] 0x00007ff7a0a4176b guest_kernel_sched_priority_affinity_bounds_tests.exe+0x176b
    [rsp+0x2c8] 0x00007ff7a0a41ab8 guest_kernel_sched_priority_affinity_bounds_tests.exe+0x1ab8
    [rsp+0x2f8] 0x00007ff7a0a413ba guest_kernel_sched_priority_affinity_bounds_tests.exe+0x13ba
    [rsp+0x398] 0x00007ff7a0a41080 guest_kernel_sched_priority_affinity_bounds_tests.exe+0x1080
    [rsp+0x3d8] 0x00007ffc0786dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x408] 0x00007ffc090bf2bc ntdll.dll+0x3f2bc
  all threads:
  thread 9980 '': rip 0x00007ffc091e5f04 ntdll.dll+0x165f04 rsp 0x00000000018bfbc8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc09104945 ntdll.dll+0x84945
--
   2/7498 Test #7058: guest_kernel_sched_priority_affinity_bounds ...............................................................................Exit code 0xc0000409***Exception:   0.09 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 534 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
Require failed at line 63
FATAL: abort() (SIGABRT) on thread 1664
    #0 0x00007ffbd7ee1f18 libc.prx+0x41f18
    #1 0x00007ffbd80d05c1 libc.prx+0x2305c1
    #2 0x0000000000dff990
  stack return address candidates:
    [rsp+0x8] 0x00007ffbd7ee2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffbd7ee2110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffc063b19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffc06394ad1 ucrtbase.dll+0xa4ad1
```
