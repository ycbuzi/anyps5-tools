# #29494 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48164777941
head 8d9241d882 merged into main dc51767e1b as 3f8f53f160; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2950s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8335; run 2: 99% tests passed, 1 tests failed out of 8335
failing on main too: guest_software_version_missing
new failures: guest_sandbox_certificate_race

## failure output
```
7495/8335 Test #7450: guest_sandbox_certificate_race ............................................................................................***Timeout  20.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO

          Start 7518: guest_sleep_wake
7496/8335 Test #7516: guest_nanosleep ...........................................................................................................   Passed    0.48 sec
          Start 7519: guest_sleep_wake_coarse
7497/8335 Test #7519: guest_sleep_wake_coarse ...................................................................................................   Passed    0.18 sec
          Start 7520: windows_nested_wakeable_sleep
7498/8335 Test #7520: windows_nested_wakeable_sleep .............................................................................................   Passed    0.03 sec
          Start 7521: guest_clock_pause
7499/8335 Test #7518: guest_sleep_wake ..........................................................................................................   Passed    0.50 sec
          Start 7522: guest_clock_pause_scaled
7500/8335 Test #7521: guest_clock_pause .........................................................................................................   Passed    0.36 sec
          Start 7523: guest_nanosleep_long_request
7501/8335 Test #7522: guest_clock_pause_scaled ..................................................................................................   Passed    0.31 sec
          Start 7527: guest_pthread_sem
7502/8335 Test #7513: guest_thread_cpu_clock ....................................................................................................   Passed    2.05 sec
          Start 7528: guest_pthread_cancel
7503/8335 Test #7527: guest_pthread_sem .........................................................................................................   Passed    0.40 sec
          Start 7529: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce
7504/8335 Test #7528: guest_pthread_cancel ......................................................................................................   Passed    0.44 sec
          Start 7530: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse
7505/8335 Test #7529: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce ....................................................................   Passed    0.16 sec
          Start 7531: guest_pthread_cancel_inactive_wait_cleanup_untimed_posix
7506/8335 Test #7530: guest_pthread_cancel_inactive_wait_cleanup_untimed_sce_coarse .............................................................   Passed    0.15 sec
--
   4/8335 Test #7450: guest_sandbox_certificate_race ............................................................................................***Timeout  20.37 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO

          Start  948: frame_replay_compare
   5/8335 Test  #948: frame_replay_compare ......................................................................................................   Passed   22.91 sec
          Start   43: progress_prs
   6/8335 Test #3412: agc_driver_graphics .......................................................................................................   Passed   49.21 sec
          Start   30: pr_overlap_tools
   7/8335 Test #3400: agc_graphics_profile_draw .................................................................................................   Passed   50.62 sec
          Start  192: conventions_function_bodies_shard_3
   8/8335 Test #7748: guest_file_vector .........................................................................................................   Passed   52.14 sec
          Start  252: rebase_verify_shard_1
7624/8335 Test #7656: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
FATAL: abort() (SIGABRT) on thread 1876
    #0 0x00007ffdaca84328 libc.prx+0x44328
  stack return address candidates:
    [rsp+0x8] 0x00007ffdaca845b2 libc.prx+0x445b2
    [rsp+0x18] 0x00007ffddc83b82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffddc83bb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffddc83cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff7f4073495 guest_software_version_tests.exe+0x3495
    [rsp+0x148] 0x00007ffddedf49fe ntdll.dll+0x349fe
    [rsp+0x188] 0x00007ffddeddb57d ntdll.dll+0x1b57d
    [rsp+0x1f8] 0x00007ffddee12550 ntdll.dll+0x52550
    [rsp+0x248] 0x00007ffddedda8c1 ntdll.dll+0x1a8c1
    [rsp+0x278] 0x00007ffddee12550 ntdll.dll+0x52550
    [rsp+0x378] 0x00007ff7f407176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff7f4071948 guest_software_version_tests.exe+0x
```
