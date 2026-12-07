# #29566 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47848930759
head f371cf9256 merged into main 31a0bcaeac as ce02942a61; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2282s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 8139; run 2: 99% tests passed, 3 tests failed out of 8139
failing on main too: none
new failures: guest_copy_out_arena_windows guest_http2_guest_pointers guest_np_common_state_predicates

## failure output
```
1914/8139 Test #1911: guest_copy_out_arena_windows ..............................................................................................Exit code 0xc0000409***Exception:   0.16 sec
guest copy-out arena check failed at line 54
FATAL: abort() (SIGABRT) on thread 5176
    #0 0x00007ffc465137e8 libc.prx+0x437e8
  stack return address candidates:
    [rsp+0x8] 0x00007ffc46513a72 libc.prx+0x43a72
    [rsp+0x10] 0x00007ffc6cf7bf01 KERNEL32.DLL+0x1bf01
    [rsp+0x18] 0x00007ffc6c14b82e ucrtbase.dll+0x7b82e
    [rsp+0x40] 0x00007ffc6cf7bf01 KERNEL32.DLL+0x1bf01
    [rsp+0x48] 0x00007ffc6c14bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb0] 0x00007ffc6cf7bf30 KERNEL32.DLL+0x1bf30
    [rsp+0xc8] 0x00007ffc6c14cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff64aec1809 guest_copy_out_arena_windows_tests.exe+0x1809
    [rsp+0x128] 0x00007ff64aec975d guest_copy_out_arena_windows_tests.exe+0x975d
    [rsp+0x158] 0x00007ffc6c0e8670 ucrtbase.dll+0x18670
    [rsp+0x248] 0x00007ff64aec176b guest_copy_out_arena_windows_tests.exe+0x176b
    [rsp+0x258] 0x00007ff64aec1988 guest_copy_out_arena_windows_tests.exe+0x1988
    [rsp+0x288] 0x00007ff64aec13ba guest_copy_out_arena_windows_tests.exe+0x13ba
    [rsp+0x328] 0x00007ff64aec1080 guest_copy_out_arena_windows_tests.exe+0x1080
    [rsp+0x368] 0x00007ffc6cf74f80 KERNEL32.DLL+0x14f80
    [rsp+0x398] 0x00007ffc6e47edcb ntdll.dll+0x7edcb
  all threads:
  thread 588 '': rip 0x00007ffc6e4a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a9fbb8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc6e40b77f ntdll.dll+0xb77f
      0x00007ffc6cf74f80 KERNEL32.DLL+0x14f80
--
   2/8139 Test #1911: guest_copy_out_arena_windows ..............................................................................................Exit code 0xc0000409***Exception:   0.16 sec
guest copy-out arena check failed at line 54
FATAL: abort() (SIGABRT) on thread 17720
    #0 0x00007ffc465137e8 libc.prx+0x437e8
  stack return address candidates:
    [rsp+0x8] 0x00007ffc46513a72 libc.prx+0x43a72
    [rsp+0x10] 0x00007ffc6cf7bf01 KERNEL32.DLL+0x1bf01
    [rsp+0x18] 0x00007ffc6c14b82e ucrtbase.dll+0x7b82e
    [rsp+0x40] 0x00007ffc6cf7bf01 KERNEL32.DLL+0x1bf01
    [rsp+0x48] 0x00007ffc6c14bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb0] 0x00007ffc6cf7bf30 KERNEL32.DLL+0x1bf30
    [rsp+0xc8] 0x00007ffc6c14cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff64aec1809 guest_copy_out_arena_windows_tests.exe+0x1809
5172/8139 Test #5178: guest_http2_guest_pointers ................................................................................................Exit code 0xc0000409***Exception:   2.35 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
HTTP2 guest pointer check failed at line 578
FATAL: abort() (SIGABRT) on thread 4328
    #0 0x00007ffc465137e8 libc.prx+0x437e8
  stack return address candidates:
    [rsp+0x8] 0x00007ffc46513a72 libc.prx+0x43a72
    [rsp+0x18] 0x00007ffc6c14b82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffc6c14bb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffc6c14cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff7514c1849 guest_http2_guest_pointer_tests.exe+0x1849
    [rsp+0x120] 0x00007ffc6c0e8670 ucrtbase.dll+0x18670
    [rsp+0x128] 0x00007ff7514d2b73 guest_http2_guest_pointer_tests.exe+0x12b73
    [rsp+0x130] 0x00007ffc6c0e8670 ucrtbase.dll+0x18670
    [rsp+0x140] 0x00007ffc6c0e8670 ucrtbase.dll+0x18670
    [rsp+0x218] 0x00007ffc6e41ca7f ntdll.dll+0x1ca7f
    [rsp+0x518] 0x00007ff7514c176b guest_http2_guest_pointer_tests.exe+0x176b
    [rsp+0x528] 0x00007ff7514c7d48 guest_http2_guest_pointer_tests.exe+0x7d48
    [rsp+0x558] 0x00007ff7514c13ba guest_http2_guest_pointer_tests.exe+0x13ba
    [rsp+0x5f8] 0x00007ff7514c1080 guest_http2_guest_pointer_tests.exe+0x1080
    [rsp+0x638] 0x00007ffc6cf74f80 KERNEL32.DLL+0x14f80
    [rsp+0x668] 0x00007ffc6e47edcb ntdll.dll+0x7edcb
  all threads:
  thread 3120 '': rip 0x00007ffc6e4a3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000009df898 rbp 0x0000000000000000
--
   5/8139 Test #5178: guest_http2_guest_pointers ................................................................................................Exit code 0xc0000409***Exception:   2.39 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
HTTP2 guest pointer check failed at line 578
FATAL: abort() (SIGABRT) on thread 17636
    #0 0x00007ffc465137e8 libc.prx+0x437e8
  stack return address candidates:
    [rsp+0x8] 0x00007ffc46513a72 libc.prx+0x43a72
    [rsp+0x18] 0x00007ffc6c14b82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffc6c14bb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffc6c14cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff7514c1849 guest_http2_guest_pointer_tests.exe+0x1849
6558/8139 Test #6577: guest_np_common_state_predicates ..........................................................................................***Failed    0.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2
```
