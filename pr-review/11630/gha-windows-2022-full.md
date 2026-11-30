# #11630 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46420181153
head 301e49b659 merged into main 809a271099 as 79e0701373; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 634s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7488; run 2: 99% tests passed, 4 tests failed out of 7488
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4008/7488 Test #3929: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   17.22 sec
          Start 4020: agc_shader_memory_coherent_atomic_loads
4009/7488 Test #4018: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.12 sec
          Start 4021: agc_shader_specialized_bda_abi_none
4010/7488 Test #4021: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.13 sec
          Start 4022: agc_shader_layer_specialization_release
4011/7488 Test #4022: agc_shader_layer_specialization_release ...................................................................................   Passed    0.12 sec
          Start 4023: agc_shader_layer_specialization_kept
4012/7488 Test #4023: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.12 sec
          Start 4024: agc_shader_specialized_module_release
4013/7488 Test #4024: agc_shader_specialized_module_release .....................................................................................   Passed    0.24 sec
          Start 4025: agc_shader_specialized_module_kept
4014/7488 Test #4025: agc_shader_specialized_module_kept ........................................................................................   Passed    0.13 sec
          Start 4026: agc_shader_mode_register
4015/7488 Test #4020: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.50 sec
          Start 4028: agc_shader_replay_tool
4016/7488 Test #4019: agc_shader_memory .........................................................................................................   Passed    1.56 sec
          Start 4029: agc_shared_write
4017/7488 Test #4029: agc_shared_write ..........................................................................................................   Passed    0.32 sec
          Start 4030: agc_shared_write_partial_collect
4018/7488 Test #4028: agc_shader_replay_tool ....................................................................................................   Passed    0.40 sec
          Start 4031: agc_shared_write_partial_collect_two_pass
4019/7488 Test #4030: agc_shared_write_partial_collect ..........................................................................................   Passed    0.15 sec
          Start 4032: agc_snapshot_copy_failure
4020/7488 Test #4032: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 4033: agc_spirv_branch_targets
--
  27/7488 Test #3929: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  26.44 sec

          Start  384: release_package
  28/7488 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed    7.77 sec
          Start  864: title_run
  29/7488 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   12.58 sec
          Start  382: pr_overlap_names
  30/7488 Test #4310: guest_avplayer ............................................................................................................   Passed   16.20 sec
          Start 4352: guest_ces_mbc_module
  31/7488 Test  #384: release_package ...........................................................................................................   Passed   13.27 sec
          Start 4351: guest_ces_mbc
  32/7488 Test  #382: pr_overlap_names ..........................................................................................................   Passed   13.90 sec
          Start 4317: avplayer_http_patched_modules
6681/7488 Test #6702: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.09 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7b3f718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6744
    #0 0x00007ffc5a041f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc5a042125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc803a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc8019bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc8019cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7b3f738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc82ad2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7b3f7176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7b3f71da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7b3f713ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7b3f71080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc81834f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc82afedcb ntdll.dll+0x7edcb
  all threads:
  thread 6656 '': rip 0x00007ffc82b23ec4 ntdll.dll+0xa3ec4 rsp 0x000000000125f718 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc82a8b77f ntdll.dll+0xb77f
      0x00007ffc81834f80 KERNEL32.DLL+0x14f80
      0x00007ffc82afedc
```
