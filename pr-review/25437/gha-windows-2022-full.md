# #25437 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45120581717
head 4beb92e0b4 merged into main a452afa446 as c85dd3a46c; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1043s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 6765; run 2: 99% tests passed, 3 tests failed out of 6765
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_sleep_wake

## failure output
```
6011/6765 Test #6024: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.55 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6677c18e0 arg=0000000000000000 self=00000000007bc060
FATAL: abort() (SIGABRT) on thread 5300
    #0 0x00007ffbec381518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffbec381725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffc106e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc10c2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc10c2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6677c38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc131b2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6677c176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6677c1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6677c13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6677c1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc114b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc131dedcb ntdll.dll+0x7edcb
  all threads:
  thread 4092 '': rip 0x00007ffc13203ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a9fb08 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc1316b77f ntdll.dll+0xb77f
      0x00007ffc114b4f80 KERNEL32.DLL+0x14f80
      0x00007ffc131dedcb ntdll.dll+0x7edcb
  thread 2960 '': rip 0x00007ffc13203ec4 ntdll.dll+0xa3ec4 rsp 0x000000000243f508 rbp 0x0000000000000000
--
   6/6765 Test #6024: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6677c18e0 arg=0000000000000000 self=0000000000c01ce0
FATAL: abort() (SIGABRT) on thread 73008
    #0 0x00007ffbef6f1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffbef6f1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffc106e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc10c2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc10c2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6677c38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc131b2550 ntdll.dll+0x52550
6020/6765 Test #6035: guest_sleep_wake ..........................................................................................................Exit code 0xc0000409***Exception:   1.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 6580
    #0 0x00007ffbec381518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffbec381725 libc.prx+0x41725
    [rsp+0x18] 0x00007ffbef3a390c libkernel.prx+0x10390c
    [rsp+0x28] 0x00007ffc106e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc10c2bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffbf3ad23dc libwinpthread-1.dll+0x23dc
    [rsp+0xb8] 0x00007ffc10c2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6071837b1 guest_sleep_wake_tests.exe+0x37b1
    [rsp+0x108] 0x00007ffc131b2550 ntdll.dll+0x52550
    [rsp+0x208] 0x00007ff60718176b guest_sleep_wake_tests.exe+0x176b
    [rsp+0x218] 0x00007ff607181ab8 guest_sleep_wake_tests.exe+0x1ab8
    [rsp+0x248] 0x00007ff6071813ba guest_sleep_wake_tests.exe+0x13ba
    [rsp+0x2e8] 0x00007ff607181080 guest_sleep_wake_tests.exe+0x1080
    [rsp+0x328] 0x00007ffc114b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x358] 0x00007ffc131dedcb ntdll.dll+0x7edcb
  all threads:
  thread 4028 '': rip 0x00007ffc13203ec4 ntdll.dll+0xa3ec4 rsp 0x000000000160f6b8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc1316b77f ntdll.dll+0xb77f
      0x00007ffc114b4f80 KERNEL32.DLL+0x14f80
      0x00007ffc131dedcb ntdll.dll+0x7edcb
--
   2/6765 Test #6035: guest_sleep_wake ..........................................................................................................   Passed    0.34 sec
          Start 3586: agc_shader_replay_requests
   3/6765 Test #5708: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow:
```
