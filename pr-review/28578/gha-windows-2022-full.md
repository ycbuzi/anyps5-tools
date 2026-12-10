# #28578 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48360778954
head cd87f44d4d merged into main f863b89695 as 10da6a0120; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1658s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8388; run 2: 99% tests passed, 1 tests failed out of 8388
failing on main too: guest_software_version_missing
new failures: guest_sandbox_certificate_race

## failure output
```
7524/8388 Test #7485: guest_sandbox_certificate_race ............................................................................................***Timeout  20.08 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO

          Start 7548: guest_thread_cpu_clock
7525/8388 Test #7545: guest_kernel_convert_time .................................................................................................   Passed    0.90 sec
          Start 7549: guest_kernel_clock
7526/8388 Test #7546: guest_kernel_sys_time .....................................................................................................   Passed    0.29 sec
          Start 7550: guest_socket_descriptor_flags
7527/8388 Test #7547: guest_kernel_gettimeofday .................................................................................................   Passed    0.32 sec
          Start 7551: guest_nanosleep
7528/8388 Test #7549: guest_kernel_clock ........................................................................................................   Passed    0.27 sec
          Start 7552: guest_nanosleep_timer_self_test
7529/8388 Test #7550: guest_socket_descriptor_flags .............................................................................................   Passed    0.28 sec
          Start 7553: guest_sleep_wake
7530/8388 Test #7551: guest_nanosleep ...........................................................................................................   Passed    0.45 sec
          Start 7554: guest_sleep_wake_coarse
7531/8388 Test #7554: guest_sleep_wake_coarse ...................................................................................................   Passed    0.24 sec
          Start 7555: windows_nested_wakeable_sleep
7532/8388 Test #7555: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 7556: guest_clock_pause
7533/8388 Test #7553: guest_sleep_wake ..........................................................................................................   Passed    0.59 sec
          Start 7557: guest_clock_pause_scaled
7534/8388 Test #7556: guest_clock_pause .........................................................................................................   Passed    0.39 sec
          Start 7558: guest_nanosleep_long_request
7535/8388 Test #7557: guest_clock_pause_scaled ..................................................................................................   Passed    0.35 sec
--
   5/8388 Test #7485: guest_sandbox_certificate_race ............................................................................................***Timeout  20.35 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO

          Start  972: test_executable_manifests
   6/8388 Test  #957: frame_replay_compare ......................................................................................................   Passed   33.13 sec
          Start  193: conventions_function_bodies_shard_3
   7/8388 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   34.08 sec
          Start  203: performance_bisect
   8/8388 Test   #43: progress_prs ..............................................................................................................   Passed   19.80 sec
          Start 1451: prx_thread_local_destructors
   9/8388 Test  #972: test_executable_manifests .................................................................................................   Passed   21.35 sec
          Start 3423: agc_graphics_profile_draw
7657/8388 Test #7691: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.34 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
FATAL: abort() (SIGABRT) on thread 3136
    #0 0x00007fff60677be8 libc.prx+0x47be8
  stack return address candidates:
    [rsp+0x8] 0x00007fff60677e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007fff854bb82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007fff854bbb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007fff854bcad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff6cd1d3495 guest_software_version_tests.exe+0x3495
    [rsp+0x148] 0x00007fff87f149fe ntdll.dll+0x349fe
    [rsp+0x188] 0x00007fff87efb57d ntdll.dll+0x1b57d
    [rsp+0x1f8] 0x00007fff87f32550 ntdll.dll+0x52550
    [rsp+0x248] 0x00007fff87efa8c1 ntdll.dll+0x1a8c1
    [rsp+0x278] 0x00007fff87f32550 ntdll.dll+0x52550
    [rsp+0x378] 0x00007ff6cd1d176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff6cd1d1948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x0
```
