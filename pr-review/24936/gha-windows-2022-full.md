# #24936 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48303779119
head 87a92d1160 merged into main 1e0df5eb2a as 231e052981; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1113s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 8376; run 2: 99% tests passed, 4 tests failed out of 8376
failing on main too: agc_pipeline_cache_mapped_stress guest_fios2 guest_software_version_missing
new failures: prx_thread_local_destructors
failed in one of the two runs only (not counted): guest_sandbox_certificate_race pad_sdl

## failure output
```
4662/8376 Test #4589: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start 4676: agc_shader_image_limits_refusals
4663/8376 Test #4676: agc_shader_image_limits_refusals ..........................................................................................   Passed    0.25 sec
          Start 4677: agc_shader_srt_read_patching
4664/8376 Test #4677: agc_shader_srt_read_patching ..............................................................................................   Passed    0.21 sec
          Start 4678: agc_shader_descriptor_phis
4665/8376 Test #4674: agc_shader_image_limits_table .............................................................................................   Passed    1.07 sec
          Start 4679: agc_shader_registered_view_churn
4666/8376 Test #4679: agc_shader_registered_view_churn ..........................................................................................   Passed    0.32 sec
          Start 4680: agc_shader_nested_snapshot_retry
4667/8376 Test #4678: agc_shader_descriptor_phis ................................................................................................   Passed    0.48 sec
          Start 4681: agc_shader_nested_sampler_snapshot_retry
4668/8376 Test #4675: agc_shader_image_limits_mixed .............................................................................................   Passed    0.99 sec
          Start 4682: agc_shader_nested_parent_scan_budget
4669/8376 Test #4682: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.30 sec
          Start 4683: agc_shader_table_keep
4670/8376 Test #4681: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.54 sec
4671/8376 Test #4683: agc_shader_table_keep .....................................................................................................   Passed    0.21 sec
          Start 4684: agc_shader_table_snapshot_reuse
          Start 4685: agc_shader_region_merge
4672/8376 Test #4680: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.94 sec
          Start 4686: agc_shader_table_snapshot_reuse_unmasked
4673/8376 Test #4684: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.30 sec
          Start 4687: agc_driver_image_table_vouched_lookups
4674/8376 Test #4687: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
--
   7/8376 Test #4589: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.03 sec

          Start  193: conventions_function_bodies_shard_3
   8/8376 Test #7785: guest_file_vector_large_writes ............................................................................................   Passed   17.02 sec
          Start  972: test_executable_manifests
   9/8376 Test   #43: progress_prs ..............................................................................................................   Passed   25.98 sec
          Start  957: frame_replay_compare
  10/8376 Test  #203: performance_bisect ........................................................................................................   Passed   23.44 sec
          Start  234: conventions_debt_fragments
  11/8376 Test  #193: conventions_function_bodies_shard_3 .......................................................................................   Passed   21.04 sec
          Start 3422: agc_graphics_profile_draw
  12/8376 Test  #972: test_executable_manifests .................................................................................................   Passed   20.19 sec
          Start 3435: agc_driver_graphics
5133/8376 Test #5149: guest_fios2 ...............................................................................................................Exit code 0xc0000409***Exception:   0.40 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1139 RunThread] RunThread entry=0x7ffec2bb9de0 arg=0000000000000000 self=00000002000001e0
guest_fios2 check failed at line 800
FATAL: abort() (SIGABRT) on thread 5336
    #0 0x00007ffec02e7be8 libc.prx+0x47be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffec02e7e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffee455b82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffee455bb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffee455cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff7e2301e09 guest_fios2_tests.exe+0x1e09
    [rsp+0x128] 0x00007ff7e231f4d7 guest_fios2_tests.exe+0x1f4d7
    [rsp+0x148] 0x00007ffee6c14dc9 ntdll.dll+0x14dc9
    [rsp+0x238] 0x00007ffee6c29fe1 ntdll.dll+0x29fe1
    [rsp+0x2d8] 0x00007ffee6c34acd ntdll.dll+0x34acd
    [rsp+0x348] 0x00007ff7e2302400 guest_fios2_tests.exe+0x2400
    [rsp+0x378] 0x00007ff7e2303a30 guest_fios2_tests.exe+0x3a30
    [rsp+0x3a8] 0x00007ff7e23038b0 guest_fios2_tests.exe+0x38b0
    [rsp+0x428] 0x00007ffee6c34c01 ntdll.dll+0x34c01
    [rsp+0x698] 0x00007ff7e230176b guest_fios2_tests.exe+0x176b
    [rsp+0x6a8] 0x00007ff7e2310ce8 guest_fios2_tests.exe+0x10ce8
    [rsp+0x6d8] 0x00007ff7e23013ba guest_fios2_tests.exe+0x13ba
    [rsp+0x778] 0x00007ff7e2301080 gue
```
