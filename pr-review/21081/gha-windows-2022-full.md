# #21081 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45490598303
head 3afcb24d6c merged into main 8203ed4a84 as 127c5001f9; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2407s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 6953; run 2: 99% tests passed, 4 tests failed out of 6953
failing on main too: guest_cpu_time_clocks guest_icu_utf_conversions video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_videodec2_hevc_aliases

## failure output
```
6187/6953 Test #6201: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff65e1418e0 arg=0000000000000000 self=00000000011ac060
FATAL: abort() (SIGABRT) on thread 1724
    #0 0x00007ff9356a1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ff9356a1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ff9631d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff962ccbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff962cccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff65e1438d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff965652550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff65e14176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff65e141da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff65e1413ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff65e141080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9650c4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff96567edcb ntdll.dll+0x7edcb
  all threads:
  thread 804 '': rip 0x00007ff9656a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000148fa18 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff96560b77f ntdll.dll+0xb77f
      0x00007ff9650c4f80 KERNEL32.DLL+0x14f80
      0x00007ff96567edcb ntdll.dll+0x7edcb
  thread 1468 '': rip 0x00007ff9656a3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000168f778 rbp 0x0000000000000000
--
   6/6953 Test #6201: guest_cpu_time_clocks .....................................................................................................   Passed    1.04 sec
          Start 2738: agc_driver_graphics
   7/6953 Test #4292: guest_icu_utf_conversions .................................................................................................***Timeout  10.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 2727: agc_graphics_profile_draw
   8/6953 Test #2738: agc_driver_graphics .......................................................................................................   Passed   37.75 sec
          Start  223: test_registration
   9/6953 Test #2727: agc_graphics_profile_draw .................................................................................................   Passed   37.69 sec
          Start  235: rebase_verify_shard_2
  10/6953 Test  #223: test_registration .........................................................................................................   Passed   21.03 sec
          Start  233: rebase_verify
4373/6953 Test #4292: guest_icu_utf_conversions .................................................................................................***Timeout  10.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4389: guest_job_manager_validation
4374/6953 Test #4386: guest_job_manager_registration ............................................................................................   Passed    0.28 sec
          Start 4390: guest_job_manager_dispatch
4375/6953 Test #4387: guest_job_manager_memory ..................................................................................................   Passed    0.13 sec
          Start 4391: guest_job_manager_ordering
4376/6953 Test #4389: guest_job_manager_validation ..............................................................................................   Passed    0.24 sec
          Start 4392: guest_job_manager_nested
4377/6953 Test #4388: guest_job_manager_owned_state .............................................................................................   Passed    0.28 sec
          Start 4393: guest_job_manager_limits
4378/6953 Test #4390: guest_job_manager_dispatch ................................................................................................   Passed    0.30 sec
          Start 4394: guest_job_manager_node_pool
4379/6953 Test #4391: guest_job_manager_ordering ................................................................................................   Passed    0.37 sec
          Start 4395: guest_job_manager_sequence_create
4380/6953 Test #4392: guest_job_manager_nested ..................................................................................................   Passed    0.21 sec
          Start 4396: guest_job_manager_priority
4381/6953 Test #4393: guest_job_manager_limits ..................................................................................................   Passed    0.25 sec
          Start 4397: guest_job_manager_shutdown
4382/6953 Test #4394: guest_job_manager_node_pool ..............................................
```
