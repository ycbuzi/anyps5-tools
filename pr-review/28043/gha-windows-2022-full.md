# #28043 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46949729777
head 5750504864 merged into main 5cf487d168 as 84ffde808e; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 642s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7513; run 2: 99% tests passed, 3 tests failed out of 7513
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_software_version_missing

## failure output
```
6693/7513 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.54 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6d81b18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2596
    #0 0x00007ffc6e6e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc6e6e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc91fb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc923fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc923fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d81b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc94a52550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6d81b176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6d81b1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6d81b13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6d81b1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc93a14f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc94a7edcb ntdll.dll+0x7edcb
  all threads:
  thread 5480 '': rip 0x00007ffc94aa3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e3f8c8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc94a0b77f ntdll.dll+0xb77f
      0x00007ffc93a14f80 KERNEL32.DLL+0x14f80
      0x00007ffc94a7edcb ntdll.dll+0x7edcb
  thread 424 '': rip 0x00007ffc94aa3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000103fc08 rbp 0x0000000000000000
--
   6/7513 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6d81b18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122148
    #0 0x00007ffc6e6e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc6e6e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc91fb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc923fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc923fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6d81b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc94a52550 ntdll.dll+0x52550
6826/7513 Test #6859: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 94184
    #0 0x00007ffc6e6e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc6e6e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc91fb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc923fbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc923fcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff73d363495 guest_software_version_tests.exe+0x3495
    [rsp+0x138] 0x00007ffc94a349fe ntdll.dll+0x349fe
    [rsp+0x178] 0x00007ffc94a1b57d ntdll.dll+0x1b57d
    [rsp+0x1e8] 0x00007ffc94a52550 ntdll.dll+0x52550
    [rsp+0x238] 0x00007ffc94a1a8c1 ntdll.dll+0x1a8c1
    [rsp+0x268] 0x00007ffc94a52550 ntdll.dll+0x52550
    [rsp+0x368] 0x00007ff73d36176b guest_software_version_tests.exe+0x176b
    [rsp+0x378] 0x00007ff73d361948 guest_software_version_tests.exe+0x1948
    [rsp+0x3a8] 0x00007ff73d3613ba guest_software_version_tests.exe+0x13ba
    [rsp+0x448] 0x00007ff73d361080 guest_software_version_tests.exe+0x1080
    [rsp+0x488] 0x00007ffc93a14f80 KERNEL32.DLL+0x14f80
    [rsp+0x4b8] 0x00007ffc94a7edcb ntdll.dll+0x7edcb
  all threads:
  thread 94188 '': rip 0x00007ffc94aa3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000b9f898 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc94a0b77f ntdll.dll+0xb77f
--
   1/7513 Test #6859: guest_software_version_missing ............................................................................................   Passed    0.23 sec
          Start 4038: agc_shader_replay_requests
   2/7513 Test #6380: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.26 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
w
```
