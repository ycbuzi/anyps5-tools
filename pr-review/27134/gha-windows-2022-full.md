# #27134 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45567747918
head d7092a33fb merged into main bdd2c6fa94 as 52ad073fd8; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2723s, failed targets 0; run 1: 99% tests passed, 6 tests failed out of 6978; run 2: 99% tests passed, 7 tests failed out of 6978
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks guest_net_recvmsg_name_faults guest_sce_net guest_socket_host_write_sceNetRecvmsg_tcp
failed in one of the two runs only (not counted): guest_select

## failure output
```
6210/6978 Test #6224: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6c6f318e0 arg=0000000000000000 self=00000000013897b0
FATAL: abort() (SIGABRT) on thread 6212
    #0 0x00007ff9da5c1c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ff9da5c1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffa005d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa00a9bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa00a9cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c6f338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa02f12550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6c6f3176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6c6f31da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6c6f313ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6c6f31080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffa01754f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffa02f3edcb ntdll.dll+0x7edcb
  all threads:
  thread 716 '': rip 0x00007ffa02f63ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016df918 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa02ecb77f ntdll.dll+0xb77f
      0x00007ffa01754f80 KERNEL32.DLL+0x14f80
      0x00007ffa02f3edcb ntdll.dll+0x7edcb
  thread 1156 '': rip 0x00007ffa02f63ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018df548 rbp 0x0000000000000000
--
   7/6978 Test #6224: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.88 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6c6f318e0 arg=0000000000000000 self=00000000006493b0
FATAL: abort() (SIGABRT) on thread 32040
    #0 0x00007ff9da5c1c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ff9da5c1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffa005d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa00a9bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa00a9cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c6f338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa02f12550 ntdll.dll+0x52550
5418/6978 Test #5431: guest_net_recvmsg_name_faults .............................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
guest_sce_net check failed at line 1549, sceNet errno 14
FATAL: abort() (SIGABRT) on thread 4692
    #0 0x00007ff9dbfb1c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ff9dbfb1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffa005d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa00a9bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa00a9cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e3d726de guest_sce_net_tests.exe+0x26de
    [rsp+0x1c8] 0x00007ff6e3d7c729 guest_sce_net_tests.exe+0xc729
    [rsp+0x3b8] 0x00007ff6e3da6897 guest_sce_net_tests.exe+0x36897
    [rsp+0x468] 0x00007ffa02f553e9 ntdll.dll+0x953e9
    [rsp+0x498] 0x00007ffa02f51891 ntdll.dll+0x91891
    [rsp+0x4a8] 0x00007ffa02f553e9 ntdll.dll+0x953e9
    [rsp+0x4b8] 0x00007ffa02f51891 ntdll.dll+0x91891
    [rsp+0x4d8] 0x00007ffa02f51891 ntdll.dll+0x91891
    [rsp+0x4e8] 0x00007ffa02eed4b1 ntdll.dll+0x2d4b1
    [rsp+0x508] 0x00007ffa02eed056 ntdll.dll+0x2d056
    [rsp+0x528] 0x00007ffa02eed4b1 ntdll.dll+0x2d4b1
    [rsp+0x548] 0x00007ffa02eed056 ntdll.dll+0x2d056
    [rsp+0x550] 0x00007ffa02f2b600 ntdll.dll+0x6b600
    [rsp+0x628] 0x00007ffa02eecc41 ntdll.dll+0x2cc41
    [rsp+0x6d8] 0x00007ffa02eec85f ntdll.dll+0x2c85f
--
   3/6978 Test #5431: guest_net_recvmsg_name_faults .............................................................................................Exit code 0xc0000409***Exception:   0.34 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
guest_sce_net check failed at line 1549, sceNet errno 14
FATAL: abort() (SIGABRT) on thread 74292
    #0 0x00007ff9da5c1c98 libc.prx+0x41c98
  stack return address candidates:
    [rsp+0x8] 0x00007ff9da5c1ea5 libc.prx+0x41ea5
    [rsp+0x28] 0x00007ffa005d402b KERNELBASE.dll+0
```
