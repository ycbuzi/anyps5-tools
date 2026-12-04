# #24762 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47304333539
head 151b60604f merged into main fa20db33be as 03ddbe1594; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1854s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7617; run 2: 99% tests passed, 4 tests failed out of 7617
failing on main too: agc_pipeline_cache_mapped_stress video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks

## failure output
```
4053/7617 Test #4003: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   15.94 sec
          Start 4065: agc_shader_sampler_limits
4054/7617 Test #4064: agc_shader_selected_records_direct_pair_limit .............................................................................   Passed    0.18 sec
          Start 4066: agc_shader_image_limits_table
4055/7617 Test #4063: agc_shader_selected_records_direct_image_limit ............................................................................   Passed    0.65 sec
          Start 4067: agc_shader_image_limits_mixed
4056/7617 Test #4065: agc_shader_sampler_limits .................................................................................................   Passed    0.79 sec
          Start 4068: agc_shader_image_limits_refusals
4057/7617 Test #4068: agc_shader_image_limits_refusals ..........................................................................................   Passed    0.15 sec
          Start 4069: agc_shader_srt_read_patching
4058/7617 Test #4067: agc_shader_image_limits_mixed .............................................................................................   Passed    0.86 sec
          Start 4070: agc_shader_descriptor_phis
4059/7617 Test #4066: agc_shader_image_limits_table .............................................................................................   Passed    0.96 sec
          Start 4071: agc_shader_registered_view_churn
4060/7617 Test #4069: agc_shader_srt_read_patching ..............................................................................................   Passed    0.23 sec
          Start 4072: agc_shader_nested_snapshot_retry
4061/7617 Test #4071: agc_shader_registered_view_churn ..........................................................................................   Passed    0.34 sec
          Start 4073: agc_shader_nested_sampler_snapshot_retry
4062/7617 Test #4070: agc_shader_descriptor_phis ................................................................................................   Passed    0.43 sec
          Start 4074: agc_shader_nested_parent_scan_budget
4063/7617 Test #4074: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.30 sec
          Start 4075: agc_shader_table_keep
4064/7617 Test #4073: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.58 sec
          Start 4076: agc_shader_table_snapshot_reuse
4065/7617 Test #4075: agc_shader_table_keep .....................................................................................................   Passed    0.23 sec
          Start 4077: agc_shader_region_merge
--
  29/7617 Test #4003: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.23 sec

          Start  382: pr_overlap_names
  30/7617 Test #4399: guest_avplayer ............................................................................................................   Passed   16.02 sec
          Start   49: import_audit
  31/7617 Test #1159: test_thread_local_destructors .............................................................................................   Passed    9.61 sec
          Start 4440: guest_ces_mbc
  32/7617 Test  #382: pr_overlap_names ..........................................................................................................   Passed   12.36 sec
          Start  219: conventions_unknown_nids
  33/7617 Test #4406: avplayer_http_patched_modules .............................................................................................   Passed   14.70 sec
          Start  384: release_package
  34/7617 Test   #49: import_audit ..............................................................................................................   Passed   13.44 sec
          Start 4441: guest_ces_mbc_module
6805/7617 Test #6826: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.53 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6157118e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 1792
    #0 0x00007ff8042e2ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007ff8042e2dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ff82a52402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff82a43bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff82a43cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6157138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff82cc12550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff61571176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff615711da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6157113ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff615711080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff82aea4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff82cc3edcb ntdll.dll+0x7edcb
  all threads:
  thread 7200 '': rip 0x00007ff82cc63ec4 ntdll.dll+0xa3ec4 rsp 0x000000000107f4d8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff82cbcb77f ntdll.dll+0xb77f
      0x00007ff82aea4f80 KERNEL32.DLL+0x14f80
      0x00007ff82cc3edcb ntdll.dll+0x7edcb
  
```
