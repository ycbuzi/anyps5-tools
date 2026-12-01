# #28350 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46586981169
head 2d889dbc20 merged into main 75b480e9c7 as fb5f664d51; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1246s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7494; run 2: 99% tests passed, 4 tests failed out of 7494
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
3987/7494 Test #3934: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   16.13 sec
          Start 3999: agc_shader_image_limits_refusals
3988/7494 Test #3997: agc_shader_image_limits_table .............................................................................................   Passed    0.69 sec
          Start 4000: agc_shader_srt_read_patching
3989/7494 Test #3999: agc_shader_image_limits_refusals ..........................................................................................   Passed    0.25 sec
          Start 4001: agc_shader_descriptor_phis
3990/7494 Test #4000: agc_shader_srt_read_patching ..............................................................................................   Passed    0.23 sec
          Start 4002: agc_shader_registered_view_churn
3991/7494 Test #3998: agc_shader_image_limits_mixed .............................................................................................   Passed    0.65 sec
          Start 4003: agc_shader_nested_snapshot_retry
3992/7494 Test #4001: agc_shader_descriptor_phis ................................................................................................   Passed    0.48 sec
          Start 4004: agc_shader_nested_sampler_snapshot_retry
3993/7494 Test #4002: agc_shader_registered_view_churn ..........................................................................................   Passed    0.31 sec
          Start 4005: agc_shader_nested_parent_scan_budget
3994/7494 Test #4005: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.29 sec
          Start 4006: agc_shader_table_keep
3995/7494 Test #4003: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.72 sec
          Start 4007: agc_shader_table_snapshot_reuse
3996/7494 Test #4004: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.45 sec
          Start 4008: agc_shader_region_merge
3997/7494 Test #4006: agc_shader_table_keep .....................................................................................................   Passed    0.22 sec
          Start 4009: agc_shader_table_snapshot_reuse_unmasked
3998/7494 Test #4007: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.32 sec
          Start 4010: agc_driver_image_table_vouched_lookups
3999/7494 Test #4010: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4011: agc_driver_image_table_vouch_queued_draws
--
  29/7494 Test #3934: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start 6796: guest_raise_exception
  30/7494 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   11.65 sec
          Start 4323: avplayer_http_patched_modules
  31/7494 Test  #219: conventions_unknown_nids ..................................................................................................   Passed   12.02 sec
          Start  382: pr_overlap_names
  32/7494 Test #6796: guest_raise_exception .....................................................................................................   Passed   13.32 sec
          Start 4357: guest_ces_mbc
  33/7494 Test  #864: title_run .................................................................................................................   Passed   14.64 sec
          Start 4358: guest_ces_mbc_module
  34/7494 Test #4323: avplayer_http_patched_modules .............................................................................................   Passed   15.74 sec
          Start  213: conventions_git_errors
6687/7494 Test #6708: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.42 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 489 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6a78e18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6984
    #0 0x00007ffe4f041f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe4f042125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffe755a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe7535bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe7535cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6a78e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffe77dd2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6a78e176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6a78e1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6a78e13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6a78e1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffe76a74f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffe77dfedcb ntdll.dll+0x7edcb
  all threads:
  thread 4248 '': rip 0x00007ffe77e23ec4 ntdll.dll+0xa3ec4 rsp 0x000000000140fc08 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffe77d8b77f ntdll.dll+0xb77f
      0x00007ffe76a74f80 KERNEL32.DLL+0x
```
