# #27937 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46244425156
head b4461c9dfc merged into main 1a438c86b8 as 691f0d590f; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 2388s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7447; run 2: 99% tests passed, 4 tests failed out of 7447
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_memory ngs2_core_render

## failure output
```
6824/7447 Test #6854: guest_memory ..............................................................................................................Exit code 0xc0000409***Exception:   0.53 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
resident direct mapping bookkeeping: 13.41 MiB per GiB mapped
private usage after unmapping and releasing: +1.38 MiB
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
[memory] flexible memory exhausted: request 0x1bf6c000 with 0xec000 of 0x1c000000 in use
Guest memory check failed at core/libs/tests/GuestMemory.cpp:1136
FATAL: abort() (SIGABRT) on thread 7516
    #0 0x00007ff87c1b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff87c1b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8a29f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8a262bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8a262cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff750a723e8 guest_memory_tests.exe+0x23e8
    [rsp+0x128] 0x00007ff750a9f68d guest_memory_tests.exe+0x2f68d
    [rsp+0x138] 0x00007ff8a4efb57d ntdll.dll+0x1b57d
    [rsp+0x328] 0x00007ff750a7176b guest_memory_tests.exe+0x176b
    [rsp+0x338] 0x00007ff750a93818 guest_memory_tests.exe+0x23818
    [rsp+0x368] 0x00007ff750a713ba guest_memory_tests.exe+0x13ba
    [rsp+0x408] 0x00007ff750a71080 guest_memory_tests.exe+0x1080
    [rsp+0x448] 0x00007ff8a34e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x478] 0x00007ff8a4f5edcb ntdll.dll+0x7edcb
  all threads:
  thread 1060 '': rip 0x00007ff8a4f83ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000f1f608 rbp 0x0000000000000000
--
   3/7447 Test #6854: guest_memory ..............................................................................................................Exit code 0xc0000409***Exception:   0.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
resident direct mapping bookkeeping: 13.40 MiB per GiB mapped
private usage after unmapping and releasing: +0.83 MiB
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
[memory] flexible memory exhausted: request 0x1bf6c000 with 0xec000 of 0x1c000000 in use
Guest memory check failed at core/libs/tests/GuestMemory.cpp:1136
FATAL: abort() (SIGABRT) on thread 134620
    #0 0x00007ff880091f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff880092125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8a29f402b KERNELBASE.dll+0x5402b
5850/7447 Test #5865: ngs2_core_render ..........................................................................................................Exit code 0xc0000409***Exception:   0.63 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NGS2 check failed at line 161
FATAL: abort() (SIGABRT) on thread 6124
    #0 0x00007ff880091f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff880092125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8a29f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8a262bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8a262cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff729fe1d59 ngs2_core_render_tests.exe+0x1d59
    [rsp+0x118] 0x00007ff72a02a83c ngs2_core_render_tests.exe+0x4a83c
    [rsp+0x178] 0x00007ff729fe3b90 ngs2_core_render_tests.exe+0x3b90
    [rsp+0x298] 0x00007ff729fe3b90 ngs2_core_render_tests.exe+0x3b90
    [rsp+0x3d8] 0x00007ff72a0313d6 ngs2_core_render_tests.exe+0x513d6
    [rsp+0x3f8] 0x00007ff8a4ef4fe5 ntdll.dll+0x14fe5
    [rsp+0x438] 0x00007ff8a4efea93 ntdll.dll+0x1ea93
    [rsp+0x478] 0x00007ff8a4f09d21 ntdll.dll+0x29d21
    [rsp+0x4e8] 0x00007ff8a4f09fe1 ntdll.dll+0x29fe1
    [rsp+0x518] 0x00007ff8a4f09ac3 ntdll.dll+0x29ac3
    [rsp+0x588] 0x00007ff8a4f14acd ntdll.dll+0x34acd
    [rsp+0x648] 0x00007ff8a4efca7f ntdll.dll+0x1ca7f
    [rsp+0x698] 0x00007ff8a4efbf5a ntdll.dll+0x1bf5a
    [rsp+0x6d8] 0x00007ff8a4f14cac ntdll.dll+0x34cac
    [rsp+0x718] 0x00007ff8a4f149fe ntdll.dll+0x349fe
--
   6/7447 Test #5865: ngs2_core_render ..........................................................................................................Exit code 0xc0000409***Exception:   0.74 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NGS2 check failed at line 161
FATAL: abort() (SIGABRT) on thread 134980
    #0 0x00007ff880091f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff880092125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8a29f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8a262
```
