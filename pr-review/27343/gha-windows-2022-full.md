# #27343 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46967579440
head dee29983de merged into main 4131f5185a as c008e6be1f; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1415s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7502; run 2: 99% tests passed, 4 tests failed out of 7502
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4000/7502 Test #3942: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   17.09 sec
          Start 4012: agc_shader_nested_sampler_snapshot_retry
4001/7502 Test #4010: agc_shader_registered_view_churn ..........................................................................................   Passed    0.32 sec
          Start 4013: agc_shader_nested_parent_scan_budget
4002/7502 Test #4013: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.18 sec
          Start 4014: agc_shader_table_keep
4003/7502 Test #4012: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.59 sec
          Start 4015: agc_shader_table_snapshot_reuse
4004/7502 Test #4014: agc_shader_table_keep .....................................................................................................   Passed    0.22 sec
          Start 4016: agc_shader_region_merge
4005/7502 Test #4011: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.88 sec
          Start 4017: agc_shader_table_snapshot_reuse_unmasked
4006/7502 Test #4015: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.29 sec
          Start 4018: agc_driver_image_table_vouched_lookups
4007/7502 Test #4018: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4019: agc_driver_image_table_vouch_queued_draws
4008/7502 Test #4019: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.01 sec
          Start 4020: agc_shader_type_zero_image_materialization
4009/7502 Test #4016: agc_shader_region_merge ...................................................................................................   Passed    0.23 sec
          Start 4021: agc_shader_frontend_pair
4010/7502 Test #4020: agc_shader_type_zero_image_materialization ................................................................................   Passed    0.14 sec
          Start 4022: agc_shader_quad_mask_no_demote
4011/7502 Test #4021: agc_shader_frontend_pair ..................................................................................................   Passed    0.24 sec
          Start 4023: agc_shader_spanned_shuffle_memory
4012/7502 Test #4017: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.33 sec
          Start 4024: agc_shader_frontend_pair_off
--
  26/7502 Test #3942: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.05 sec

          Start  864: title_run
  27/7502 Test #1157: test_thread_local_destructors .............................................................................................   Passed    8.67 sec
          Start  379: pr_overlap_merge_bases
  28/7502 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed    8.91 sec
          Start  219: conventions_unknown_nids
  29/7502 Test #4324: guest_avplayer ............................................................................................................   Passed   16.22 sec
          Start 6804: guest_raise_exception
  30/7502 Test  #864: title_run .................................................................................................................   Passed   14.98 sec
          Start 4366: guest_ces_mbc_module
  31/7502 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   12.68 sec
          Start  227: test_registration_DisabledScriptRegistrationTests
6696/7502 Test #6716: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.20 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7e99018e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5996
    #0 0x00007ff88e1e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff88e1e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8b21c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8b262bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8b262cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7e99038d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8b4c92550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7e990176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7e9901da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7e99013ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7e9901080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff8b41a4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff8b4cbedcb ntdll.dll+0x7edcb
  all threads:
  thread 7448 '': rip 0x00007ff8b4ce3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014ef458 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff8b4c4b77f ntdll.dll+0xb77f
   
```
