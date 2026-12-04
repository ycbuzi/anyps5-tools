# #26232 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47226226806
head 3e9b84c938 merged into main 5ff6ec4365 as 5efb6ed789; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1079s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7573; run 2: 99% tests passed, 5 tests failed out of 7573
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress guest_sandbox_certificate_race

## failure output
```
4031/7573 Test #3973: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   17.01 sec
          Start 4043: agc_shader_nested_sampler_snapshot_retry
4032/7573 Test #4041: agc_shader_registered_view_churn ..........................................................................................   Passed    0.28 sec
          Start 4044: agc_shader_nested_parent_scan_budget
4033/7573 Test #4044: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.28 sec
          Start 4045: agc_shader_table_keep
4034/7573 Test #4045: agc_shader_table_keep .....................................................................................................   Passed    0.21 sec
          Start 4046: agc_shader_table_snapshot_reuse
4035/7573 Test #4043: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.55 sec
          Start 4047: agc_shader_region_merge
4036/7573 Test #4042: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.72 sec
          Start 4048: agc_shader_table_snapshot_reuse_unmasked
4037/7573 Test #4047: agc_shader_region_merge ...................................................................................................   Passed    0.22 sec
          Start 4049: agc_driver_image_table_vouched_lookups
4038/7573 Test #4049: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4050: agc_driver_image_table_vouch_queued_draws
4039/7573 Test #4046: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.30 sec
          Start 4051: agc_shader_type_zero_image_materialization
4040/7573 Test #4050: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.02 sec
          Start 4052: agc_shader_frontend_pair
4041/7573 Test #4048: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.31 sec
          Start 4053: agc_shader_quad_mask_no_demote
4042/7573 Test #4051: agc_shader_type_zero_image_materialization ................................................................................   Passed    0.12 sec
          Start 4054: agc_shader_spanned_shuffle_memory
4043/7573 Test #4054: agc_shader_spanned_shuffle_memory .........................................................................................   Passed    0.12 sec
          Start 4055: agc_shader_frontend_pair_off
--
  26/7573 Test #3973: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start 1157: test_thread_local_destructors
  27/7573 Test #4369: guest_avplayer ............................................................................................................   Passed   16.00 sec
          Start  864: title_run
  28/7573 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   13.11 sec
          Start  382: pr_overlap_names
  29/7573 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed    9.67 sec
          Start 6873: guest_raise_exception
  30/7573 Test #1157: test_thread_local_destructors .............................................................................................   Passed   10.33 sec
          Start 4376: avplayer_http_patched_modules
  31/7573 Test  #382: pr_overlap_names ..........................................................................................................   Passed   11.79 sec
          Start  219: conventions_unknown_nids
6764/7573 Test #6785: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6394c18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1460
    #0 0x00007ffe408b2398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffe408b25a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffe62bc402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe62a5bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe62a5cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6394c38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffe650f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6394c176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6394c1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6394c13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6394c1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffe638b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffe6511edcb ntdll.dll+0x7edcb
  all threads:
  thread 1140 '': rip 0x00007ffe65143ec4 ntdll.dll+0xa3ec4 rsp 0x00000000017ef6c8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffe650ab77f ntdll.dll+0xb77f
      0x00007ffe638b4f80 K
```
