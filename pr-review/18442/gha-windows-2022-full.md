# #18442 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46485389277
head ab33fddebc merged into main 76d0a4a7dc as 2b3a6b6f0b; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1801s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7496; run 2: 99% tests passed, 3 tests failed out of 7496
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: jsc_content_search_utilities
failed in one of the two runs only (not counted): guest_cpu_time_clocks

## failure output
```
6690/7496 Test #6710: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.71 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff60c7118e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2024
    #0 0x00007fffbb4a1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fffbb4a2125 libc.prx+0x42125
    [rsp+0x28] 0x00007fffe026402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffdffabb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffdffacad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff60c7138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fffe2872550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff60c71176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff60c711da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff60c7113ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff60c711080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fffe1734f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fffe289edcb ntdll.dll+0x7edcb
  all threads:
  thread 3852 '': rip 0x00007fffe28c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000a2f748 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffe282b77f ntdll.dll+0xb77f
      0x00007fffe1734f80 KERNEL32.DLL+0x14f80
      0x00007fffe289edcb ntdll.dll+0x7edcb
  thread 5400 '': rip 0x00007fffe28c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c2f548 rbp 0x0000000000000000
--
   6/7496 Test #6710: guest_cpu_time_clocks .....................................................................................................   Passed    1.01 sec
          Start 4347: guest_ces_unicode
   7/7496 Test #4348: guest_ces_unicode_module ..................................................................................................   Passed   57.46 sec
          Start 6762: guest_pthread_mutex_contention
   8/7496 Test #4347: guest_ces_unicode .........................................................................................................   Passed   57.14 sec
          Start 2917: agc_graphics_profile_draw
   9/7496 Test #4351: guest_ces_wide ............................................................................................................   Passed   66.38 sec
          Start 2928: agc_driver_graphics
  10/7496 Test #4352: guest_ces_wide_module .....................................................................................................   Passed   67.27 sec
          Start 6932: guest_file_vector
  11/7496 Test #6762: guest_pthread_mutex_contention ............................................................................................   Passed   41.83 sec
          Start  241: rebase_verify_shard_2
  12/7496 Test #6932: guest_file_vector .........................................................................................................   Passed   32.67 sec
4841/7496 Test #4858: jsc_content_search_utilities ..............................................................................................Exit code 0xc0000374***Exception:   0.22 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 507 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4861: jsc_wtf_log_always
4842/7496 Test #4859: jsc_api_bridge_text .......................................................................................................   Passed    0.15 sec
          Start 4862: jsc_wtf_log_always_stderr
4843/7496 Test #4861: jsc_wtf_log_always ........................................................................................................   Passed    0.14 sec
          Start 4863: jsc_wtf_logger
4844/7496 Test #4862: jsc_wtf_log_always_stderr .................................................................................................   Passed    0.14 sec
          Start 4864: jsc_sanitize_stack
4845/7496 Test #4860: jsc_wtf_threading .........................................................................................................   Passed    0.26 sec
          Start 4865: jsc_array_buffer_contents
4846/7496 Test #4864: jsc_sanitize_stack ........................................................................................................   Passed    0.14 sec
          Start 4866: guest_json_legacy_self
4847/7496 Test #4865: jsc_array_buffer_contents .................................................................................................   Passed    0.25 sec
          Start 4867: guest_json_modern_termination_healthy
4848/7496 Test #4863: jsc_wtf_logger ............................................................................................................   Passed    0.29 sec
          Start 4868: guest_json_modern_termination_exception_before_1
4849/7496 Test #4866: guest_json_legacy_self ....................................................................................................   Passed    0.17 sec
          Start 4869: guest_json_modern_termination_exception_after_1
4850/7496 Test #4867: guest_json_modern_termination_healthy ..........................................................
```
