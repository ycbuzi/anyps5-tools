# #28945 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47569300182
head ceb0c556e7 merged into main e024c32460 as e5a99023ed; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1812s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7922; run 2: 99% tests passed, 5 tests failed out of 7922
failing on main too: agc_pipeline_cache_mapped_stress video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): run_report

## failure output
```
4320/7922 Test #4264: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   18.77 sec
          Start 4333: agc_shader_nested_snapshot_retry
4321/7922 Test #4331: agc_shader_descriptor_phis ................................................................................................   Passed    0.32 sec
          Start 4334: agc_shader_nested_sampler_snapshot_retry
4322/7922 Test #4332: agc_shader_registered_view_churn ..........................................................................................   Passed    0.37 sec
          Start 4335: agc_shader_nested_parent_scan_budget
4323/7922 Test #4335: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.19 sec
          Start 4336: agc_shader_table_keep
4324/7922 Test #4334: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.49 sec
          Start 4337: agc_shader_table_snapshot_reuse
4325/7922 Test #4336: agc_shader_table_keep .....................................................................................................   Passed    0.23 sec
          Start 4338: agc_shader_region_merge
4326/7922 Test #4337: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.30 sec
          Start 4339: agc_shader_table_snapshot_reuse_unmasked
4327/7922 Test #4333: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.97 sec
          Start 4340: agc_driver_image_table_vouched_lookups
4328/7922 Test #4338: agc_shader_region_merge ...................................................................................................   Passed    0.24 sec
          Start 4341: agc_driver_image_table_vouch_queued_draws
4329/7922 Test #4340: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.02 sec
          Start 4342: agc_shader_type_zero_image_materialization
4330/7922 Test #4341: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.01 sec
          Start 4343: agc_shader_frontend_pair
4331/7922 Test #4339: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.29 sec
          Start 4344: agc_shader_quad_mask_no_demote
4332/7922 Test #4342: agc_shader_type_zero_image_materialization ................................................................................   Passed    0.23 sec
          Start 4345: agc_shader_spanned_shuffle_memory
--
  16/7922 Test #4264: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.75 sec

          Start  227: conventions_debt_fragments
  17/7922 Test  #245: rebase_verify .............................................................................................................   Passed   26.24 sec
          Start  366: agc_test_split
  18/7922 Test  #183: conventions_function_bodies ...............................................................................................   Passed   29.03 sec
          Start  373: pr_overlap_exports
  19/7922 Test #7071: guest_sandbox_certificate_race ............................................................................................   Passed   16.61 sec
          Start 4707: guest_ces_wide_shard_0
  20/7922 Test  #227: conventions_debt_fragments ................................................................................................   Passed   18.20 sec
          Start 4661: guest_avplayer
  21/7922 Test  #366: agc_test_split ............................................................................................................   Passed   17.36 sec
          Start 1367: test_thread_local_destructors
7105/7922 Test #7127: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.38 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1142 RunThread] RunThread entry=0x7ff6c6e618e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 4980
    #0 0x00007ffe85de2be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffe85de2e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffeb738402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffeb7adbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffeb7adcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6c6e638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffeb9db2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6c6e6176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6c6e61da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6c6e613ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6c6e61080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffeb7d54f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffeb9ddedcb ntdll.dll+0x7edcb
  all threads:
  thread 7064 '': rip 0x00007ffeb9e03ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016af5f8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffeb9d6b77f ntdll.dll+0xb77f
      0x00007ffeb7d54
```
