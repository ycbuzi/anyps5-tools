# #28636 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46849563533
head 539dcb8192 merged into main fc294cbbb5 as 233eefa30b; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 569s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7498; run 2: 99% tests passed, 4 tests failed out of 7498
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
3991/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   16.36 sec
          Start 4003: agc_shader_image_limits_refusals
3992/7498 Test #4001: agc_shader_image_limits_table .............................................................................................   Passed    0.80 sec
          Start 4004: agc_shader_srt_read_patching
3993/7498 Test #4003: agc_shader_image_limits_refusals ..........................................................................................   Passed    0.16 sec
          Start 4005: agc_shader_descriptor_phis
3994/7498 Test #4004: agc_shader_srt_read_patching ..............................................................................................   Passed    0.20 sec
          Start 4006: agc_shader_registered_view_churn
3995/7498 Test #4002: agc_shader_image_limits_mixed .............................................................................................   Passed    0.71 sec
          Start 4007: agc_shader_nested_snapshot_retry
3996/7498 Test #4006: agc_shader_registered_view_churn ..........................................................................................   Passed    0.20 sec
          Start 4008: agc_shader_nested_sampler_snapshot_retry
3997/7498 Test #4005: agc_shader_descriptor_phis ................................................................................................   Passed    0.58 sec
          Start 4009: agc_shader_nested_parent_scan_budget
3998/7498 Test #4009: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.18 sec
          Start 4010: agc_shader_table_keep
3999/7498 Test #4010: agc_shader_table_keep .....................................................................................................   Passed    0.10 sec
          Start 4011: agc_shader_table_snapshot_reuse
4000/7498 Test #4008: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.56 sec
          Start 4012: agc_shader_region_merge
4001/7498 Test #4007: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.77 sec
          Start 4013: agc_shader_table_snapshot_reuse_unmasked
4002/7498 Test #4011: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.30 sec
          Start 4014: agc_driver_image_table_vouched_lookups
4003/7498 Test #4014: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4015: agc_driver_image_table_vouch_queued_draws
--
  28/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.04 sec

          Start 1158: test_thread_local_destructors_shard_1
  29/7498 Test #4320: guest_avplayer ............................................................................................................   Passed   16.05 sec
          Start 6800: guest_raise_exception
  30/7498 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed   10.76 sec
          Start 4327: avplayer_http_patched_modules
  31/7498 Test  #382: pr_overlap_names ..........................................................................................................   Passed   12.76 sec
          Start 4361: guest_ces_mbc
  32/7498 Test #6800: guest_raise_exception .....................................................................................................   Passed   12.92 sec
          Start 4362: guest_ces_mbc_module
  33/7498 Test  #864: title_run .................................................................................................................   Passed   15.57 sec
          Start  213: conventions_git_errors
6693/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.54 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6c17018e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 4148
    #0 0x00007ff99ad71f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff99ad72125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff9bf98402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff9bfe2bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff9bfe2cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c17038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff9c23b2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6c170176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6c1701da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6c17013ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6c1701080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff9c0ee4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff9c23dedcb ntdll.dll+0x7edcb
  all threads:
  thread 5152 '': rip 0x00007ff9c2403ec4 ntdll.dll+0xa3ec4 rsp 0x000000000120f5a8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff9c236b77f ntdll.dll+0xb77f
      0x00007ff9c0e
```
