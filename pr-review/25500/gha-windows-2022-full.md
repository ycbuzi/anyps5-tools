# #25500 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head 52a2698a89 merged into main b3c7769bc5 as 6294d72f43; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 2239s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7488; run 2: 99% tests passed, 3 tests failed out of 7488
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_np_manager

## failure output
```
6682/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.24 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7690818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6280
    #0 0x00007ff906071f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff906072125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff93862402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff93853bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff93853cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7690838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff93ab52550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff76908176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff769081da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7690813ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff769081080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9399f4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff93ab7edcb ntdll.dll+0x7edcb
  all threads:
  thread 3800 '': rip 0x00007ff93aba3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000114fb18 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff93ab0b77f ntdll.dll+0xb77f
      0x00007ff9399f4f80 KERNEL32.DLL+0x14f80
      0x00007ff93ab7edcb ntdll.dll+0x7edcb
  thread 7076 '': rip 0x00007ff93aba3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000134f568 rbp 0x0000000000000000
--
   6/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................   Passed    1.01 sec
          Start 4343: guest_ces_unicode
   7/7488 Test #4344: guest_ces_unicode_module ..................................................................................................   Passed   57.21 sec
          Start 2928: agc_driver_graphics
   8/7488 Test #4343: guest_ces_unicode .........................................................................................................   Passed   57.99 sec
          Start 2917: agc_graphics_profile_draw
   9/7488 Test #4348: guest_ces_wide_module .....................................................................................................   Passed   66.82 sec
          Start 6924: guest_file_vector
  10/7488 Test #4347: guest_ces_wide ............................................................................................................   Passed   67.04 sec
          Start 6754: guest_pthread_mutex_contention
  11/7488 Test #6924: guest_file_vector .........................................................................................................   Passed   31.74 sec
          Start  241: rebase_verify_shard_2
  12/7488 Test #6754: guest_pthread_mutex_contention ............................................................................................   Passed   31.70 sec
5972/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.23 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 1776
    #0 0x00007ff9133f1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff9133f2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff93862402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff93853bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff93853cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff663841a9a guest_np_manager_tests.exe+0x1a9a
    [rsp+0x118] 0x00007ff6638465b1 guest_np_manager_tests.exe+0x65b1
    [rsp+0x688] 0x00007ff93ab14fe5 ntdll.dll+0x14fe5
    [rsp+0x6c8] 0x00007ff93ab17a6a ntdll.dll+0x17a6a
    [rsp+0x7b8] 0x00007ff93ab1a8c1 ntdll.dll+0x1a8c1
    [rsp+0x7e8] 0x00007ff93ab1c94d ntdll.dll+0x1c94d
    [rsp+0x7f8] 0x00007ff9384d208b ucrtbase.dll+0x1208b
    [rsp+0x828] 0x00007ff93ab1b57d ntdll.dll+0x1b57d
    [rsp+0x868] 0x00007ff91a858d5f libwinpthread-1.dll+0x8d5f
    [rsp+0x878] 0x00007ff9134e3fda libc.prx+0x133fda
    [rsp+0x898] 0x00007ff93ab52550 ntdll.dll+0x52550
    [rsp+0x8b8] 0x00007ff93ab1ea93 ntdll.dll+0x1ea93
    [rsp+0x958] 0x00007ff93ab1c94d ntdll.dll+0x1c94d
    [rsp+0x9c8] 0x00007ff93ab1c94d ntdll.dll+0x1c94d
    [rsp+0xa18] 0x00007ff93ab1bf5a ntdll.dll+0x1bf5a
--
   1/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an i
```
