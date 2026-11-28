# #24873 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45517695820
head 4f72fad6ec merged into main fc54d18d8d as a766540d7a; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1451s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 6958; run 2: 99% tests passed, 4 tests failed out of 6958
failing on main too: guest_icu_utf_conversions video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: nkwebkit_registrabledomain
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
6193/6958 Test #6206: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff762d718e0 arg=0000000000000000 self=0000000000a897a0
FATAL: abort() (SIGABRT) on thread 5912
    #0 0x00007ffbccc71dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffbccc71fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffbfddd402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbfdacbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffbfdaccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff762d738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc00452550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff762d7176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff762d71da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff762d713ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff762d71080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffbfeae4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc0047edcb ntdll.dll+0x7edcb
  all threads:
  thread 5564 '': rip 0x00007ffc004a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000d6fa38 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc0040b77f ntdll.dll+0xb77f
      0x00007ffbfeae4f80 KERNEL32.DLL+0x14f80
      0x00007ffc0047edcb ntdll.dll+0x7edcb
  thread 4672 '': rip 0x00007ffc004a3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000f6f898 rbp 0x0000000000000000
--
   6/6958 Test #6206: guest_cpu_time_clocks .....................................................................................................   Passed    1.07 sec
          Start 2728: agc_graphics_profile_draw
   7/6958 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.06 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 2739: agc_driver_graphics
   8/6958 Test #2728: agc_graphics_profile_draw .................................................................................................   Passed   42.67 sec
          Start  223: test_registration
   9/6958 Test #2739: agc_driver_graphics .......................................................................................................   Passed   42.51 sec
          Start  235: rebase_verify_shard_2
  10/6958 Test  #223: test_registration .........................................................................................................   Passed   24.08 sec
          Start  233: rebase_verify
4368/6958 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.02 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

4369/6958 Test #4381: guest_ipmi_noops ..........................................................................................................   Passed    0.25 sec
          Start 4384: guest_job_manager_profiler
          Start 4385: guest_job_manager_profiler_gpu
4370/6958 Test #4382: guest_ipmi_config_estimators ..............................................................................................   Passed    0.23 sec
          Start 4386: guest_job_manager_compute_progress
4371/6958 Test #4383: guest_ipmi_config_defaults ................................................................................................   Passed    0.11 sec
          Start 4387: guest_job_manager_failures
4372/6958 Test #4385: guest_job_manager_profiler_gpu ............................................................................................***Skipped   0.26 sec
          Start 4388: guest_job_manager_registration
4373/6958 Test #4386: guest_job_manager_compute_progress ........................................................................................   Passed    0.24 sec
          Start 4389: guest_job_manager_memory
4374/6958 Test #4387: guest_job_manager_failures ................................................................................................   Passed    0.27 sec
          Start 4390: guest_job_manager_owned_state
4375/6958 Test #4389: guest_job_manager_memory ..................................................................................................   Passed    0.14 sec
          Start 4391: guest_job_manager_validation
4376/6958 Test #4384: guest_job_manager_profiler ................................................................................................   Passed    0.51 sec
          Start 4392: guest_job_manager_dispatch
4377/6958 Test #4388: guest_job_manager_registration .............................
```
