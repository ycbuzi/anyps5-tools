# #27937 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46680371785
head 341cf83594 merged into main 4a7fd1c405 as b2388fba1c; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1913s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7501; run 2: 99% tests passed, 4 tests failed out of 7501
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_memory ngs2_core_render

## failure output
```
6877/7501 Test #6908: guest_memory ..............................................................................................................Exit code 0xc0000409***Exception:   0.26 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
resident direct mapping bookkeeping: 13.41 MiB per GiB mapped
private usage after unmapping and releasing: +1.40 MiB
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
[memory] flexible memory exhausted: request 0x1bf68000 with 0xf0000 of 0x1c000000 in use
Guest memory check failed at core/libs/tests/GuestMemory.cpp:1136
FATAL: abort() (SIGABRT) on thread 7772
    #0 0x00007ff879e51f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff879e52125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff89d97402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff89df2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff89df2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7ff4c23e8 guest_memory_tests.exe+0x23e8
    [rsp+0x128] 0x00007ff7ff4f26bf guest_memory_tests.exe+0x326bf
    [rsp+0x148] 0x00007ff8a01fb57d ntdll.dll+0x1b57d
    [rsp+0x338] 0x00007ff7ff4c176b guest_memory_tests.exe+0x176b
    [rsp+0x348] 0x00007ff7ff4e5ea8 guest_memory_tests.exe+0x25ea8
    [rsp+0x378] 0x00007ff7ff4c13ba guest_memory_tests.exe+0x13ba
    [rsp+0x418] 0x00007ff7ff4c1080 guest_memory_tests.exe+0x1080
    [rsp+0x458] 0x00007ff89f334f80 KERNEL32.DLL+0x14f80
    [rsp+0x488] 0x00007ff8a025edcb ntdll.dll+0x7edcb
  all threads:
  thread 6384 '': rip 0x00007ff8a0283ec4 ntdll.dll+0xa3ec4 rsp 0x00000000017df888 rbp 0x0000000000000000
--
   4/7501 Test #6908: guest_memory ..............................................................................................................Exit code 0xc0000409***Exception:   0.35 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
resident direct mapping bookkeeping: 13.40 MiB per GiB mapped
private usage after unmapping and releasing: +0.83 MiB
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
[memory] flexible memory exhausted: request 0x1bf68000 with 0xf0000 of 0x1c000000 in use
Guest memory check failed at core/libs/tests/GuestMemory.cpp:1136
FATAL: abort() (SIGABRT) on thread 708
    #0 0x00007ff879e51f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff879e52125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff89d97402b KERNELBASE.dll+0x5402b
5903/7501 Test #5917: ngs2_core_render ..........................................................................................................Exit code 0xc0000409***Exception:   0.56 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NGS2 check failed at line 161
FATAL: abort() (SIGABRT) on thread 3320
    #0 0x00007ff879e51f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff879e52125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff89d97402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff89df2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff89df2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7f1e51d59 ngs2_core_render_tests.exe+0x1d59
    [rsp+0x118] 0x00007ff7f1e9a83c ngs2_core_render_tests.exe+0x4a83c
    [rsp+0x178] 0x00007ff7f1e53b90 ngs2_core_render_tests.exe+0x3b90
    [rsp+0x298] 0x00007ff7f1e53b90 ngs2_core_render_tests.exe+0x3b90
    [rsp+0x3d8] 0x00007ff7f1ea13d6 ngs2_core_render_tests.exe+0x513d6
    [rsp+0x3f8] 0x00007ff8a01f4fe5 ntdll.dll+0x14fe5
    [rsp+0x438] 0x00007ff8a01fea93 ntdll.dll+0x1ea93
    [rsp+0x478] 0x00007ff8a0209d21 ntdll.dll+0x29d21
    [rsp+0x4e8] 0x00007ff8a0209fe1 ntdll.dll+0x29fe1
    [rsp+0x518] 0x00007ff8a0209ac3 ntdll.dll+0x29ac3
    [rsp+0x588] 0x00007ff8a0214acd ntdll.dll+0x34acd
    [rsp+0x648] 0x00007ff8a01fca7f ntdll.dll+0x1ca7f
    [rsp+0x698] 0x00007ff8a01fbf5a ntdll.dll+0x1bf5a
    [rsp+0x6d8] 0x00007ff8a0214cac ntdll.dll+0x34cac
    [rsp+0x718] 0x00007ff8a02149fe ntdll.dll+0x349fe
--
   6/7501 Test #5917: ngs2_core_render ..........................................................................................................Exit code 0xc0000409***Exception:   0.63 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NGS2 check failed at line 161
FATAL: abort() (SIGABRT) on thread 7592
    #0 0x00007ff879e51f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff879e52125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff89d97402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff89df2bb04 
```
