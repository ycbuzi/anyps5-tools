# #18272 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47583592470
head 5494dabcfb merged into main fcf49877e7 as ae4f9272f3; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2272s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7938; run 2: 99% tests passed, 4 tests failed out of 7938
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_audio_out guest_audio_out_volume_bounds
failed in one of the two runs only (not counted): guest_set_env

## failure output
```
4633/7938 Test #4650: guest_audio_out ...........................................................................................................Exit code 0xc0000409***Exception:   0.24 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 4800
    #0 0x00007ff8ea6d2c68 libc.prx+0x42c68
  stack return address candidates:
    [rsp+0x8] 0x00007ff8ea6d2e95 libc.prx+0x42e95
    [rsp+0x28] 0x00007ff9096e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff90943bb04 ucrtbase.dll+0x7bb04
    [rsp+0x80] 0x00007ff9093d8670 ucrtbase.dll+0x18670
    [rsp+0xb8] 0x00007ff90943cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff735515431 guest_audio_out_tests.exe+0x5431
    [rsp+0x120] 0x00007ff9093d8670 ucrtbase.dll+0x18670
    [rsp+0x168] 0x00007ff90bb5716b ntdll.dll+0x1716b
    [rsp+0x228] 0x00007ff90bb54dc9 ntdll.dll+0x14dc9
    [rsp+0x268] 0x00007ff90bb5ea93 ntdll.dll+0x1ea93
    [rsp+0x2a8] 0x00007ff90bb69d21 ntdll.dll+0x29d21
    [rsp+0x318] 0x00007ff90bb69fe1 ntdll.dll+0x29fe1
    [rsp+0x3b8] 0x00007ff90bb74acd ntdll.dll+0x34acd
    [rsp+0x478] 0x00007ff90bb5ca7f ntdll.dll+0x1ca7f
    [rsp+0x588] 0x00007ff90bb5b57d ntdll.dll+0x1b57d
    [rsp+0x5f8] 0x00007ff90bb92550 ntdll.dll+0x52550
    [rsp+0x648] 0x00007ff90bb5a8c1 ntdll.dll+0x1a8c1
    [rsp+0x678] 0x00007ff90bb92550 ntdll.dll+0x52550
    [rsp+0x778] 0x00007ff73551176b guest_audio_out_tests.exe+0x176b
    [rsp+0x788] 0x00007ff735511998 guest_audio_out_tests.exe+0x1998
--
   4/7938 Test #4650: guest_audio_out ...........................................................................................................Exit code 0xc0000409***Exception:   0.30 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 131880
    #0 0x00007ff8ea332c68 libc.prx+0x42c68
  stack return address candidates:
    [rsp+0x8] 0x00007ff8ea332e95 libc.prx+0x42e95
    [rsp+0x28] 0x00007ff9096e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff90943bb04 ucrtbase.dll+0x7bb04
    [rsp+0x80] 0x00007ff9093d8670 ucrtbase.dll+0x18670
    [rsp+0xb8] 0x00007ff90943cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff735515431 guest_audio_out_tests.exe+0x5431
    [rsp+0x120] 0x00007ff9093d8670 ucrtbase.dll+0x18670
4643/7938 Test #4659: guest_audio_out_volume_bounds .............................................................................................Exit code 0xc0000409***Exception:   0.13 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 608
    #0 0x00007ff8ea6d2c68 libc.prx+0x42c68
  stack return address candidates:
    [rsp+0x8] 0x00007ff8ea6d2e95 libc.prx+0x42e95
    [rsp+0x28] 0x00007ff9096e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff90943bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff90943cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7a4573465 guest_audio_out_volume_bounds_tests.exe+0x3465
    [rsp+0x128] 0x00007ff90bb92550 ntdll.dll+0x52550
    [rsp+0x1a8] 0x00007ff90bb92550 ntdll.dll+0x52550
    [rsp+0x2a8] 0x00007ff7a457176b guest_audio_out_volume_bounds_tests.exe+0x176b
    [rsp+0x2b8] 0x00007ff7a4571948 guest_audio_out_volume_bounds_tests.exe+0x1948
    [rsp+0x2e8] 0x00007ff7a45713ba guest_audio_out_volume_bounds_tests.exe+0x13ba
    [rsp+0x388] 0x00007ff7a4571080 guest_audio_out_volume_bounds_tests.exe+0x1080
    [rsp+0x3c8] 0x00007ff90a644f80 KERNEL32.DLL+0x14f80
    [rsp+0x3f8] 0x00007ff90bbbedcb ntdll.dll+0x7edcb
  all threads:
  thread 5084 '': rip 0x00007ff90bbe3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e1f608 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff90bb4b77f ntdll.dll+0xb77f
      0x00007ff90a644f80 KERNEL32.DLL+0x14f80
      0x00007ff90bbbedcb ntdll.dll+0x7edcb
  thread 7928 '': rip 0x00007ff90bbe3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000101f738 rbp 0x0000000000000000
--
   3/7938 Test #4659: guest_audio_out_volume_bounds .............................................................................................Exit code 0xc0000409***Exception:   0.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 135720
    #0 0x00007ff8ea332c68 libc.prx+0x42c68
  stack return address candidates:
    [rsp+0x8] 0x00007ff8ea332e95 libc.prx+0x42e95
    [rsp+0x28] 0x00007ff9096e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff90943bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff90943cad1 ucrtbase.dll+0x7cad1
```
