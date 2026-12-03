# #28411 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46967579440
head 7d6d35bcb0 merged into main 4131f5185a as 623e226daf; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1737s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7522; run 2: 99% tests passed, 4 tests failed out of 7522
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4043/7522 Test #3961: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   20.59 sec
          Start 4055: agc_shader_specialized_bda_abi_none
4044/7522 Test #4055: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.24 sec
          Start 4056: agc_shader_layer_specialization_release
4045/7522 Test #4056: agc_shader_layer_specialization_release ...................................................................................   Passed    0.25 sec
          Start 4057: agc_shader_layer_specialization_kept
4046/7522 Test #4057: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.24 sec
          Start 4058: agc_shader_specialized_module_release
4047/7522 Test #4053: agc_shader_memory .........................................................................................................   Passed    1.32 sec
          Start 4059: agc_shader_specialized_module_kept
4048/7522 Test #4058: agc_shader_specialized_module_release .....................................................................................   Passed    0.12 sec
          Start 4060: agc_shader_mode_register
4049/7522 Test #4059: agc_shader_specialized_module_kept ........................................................................................   Passed    0.11 sec
          Start 4062: agc_shader_replay_tool
4050/7522 Test #4054: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.46 sec
          Start 4063: agc_shared_write
4051/7522 Test #4063: agc_shared_write ..........................................................................................................   Passed    0.33 sec
          Start 4064: agc_shared_write_partial_collect
4052/7522 Test #4062: agc_shader_replay_tool ....................................................................................................   Passed    0.42 sec
          Start 4065: agc_shared_write_partial_collect_two_pass
4053/7522 Test #4064: agc_shared_write_partial_collect ..........................................................................................   Passed    0.25 sec
          Start 4066: agc_snapshot_copy_failure
4054/7522 Test #4066: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4067: agc_spirv_branch_targets
4055/7522 Test #4065: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.27 sec
          Start 4071: agc_spirv_failure_text
--
  22/7522 Test #3961: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  27.68 sec

          Start  367: pr_overlap_exports
  23/7522 Test #6680: guest_sandbox_certificate_race ............................................................................................   Passed   16.72 sec
          Start  379: pr_overlap_merge_bases
  24/7522 Test  #360: agc_test_split ............................................................................................................   Passed   28.55 sec
          Start 4344: guest_avplayer
  25/7522 Test  #221: conventions_debt_fragments ................................................................................................   Passed   29.19 sec
          Start  864: title_run
  26/7522 Test  #367: pr_overlap_exports ........................................................................................................   Passed   25.47 sec
          Start  382: pr_overlap_names
  27/7522 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   16.07 sec
          Start 1157: test_thread_local_destructors
6715/7522 Test #6736: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.39 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 492 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7a85a18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3932
    #0 0x00007ffc04591f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc04592125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc34e4402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc3536bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc3536cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7a85a38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc37912550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7a85a176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7a85a1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7a85a13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7a85a1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc35f34f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc3793edcb ntdll.dll+0x7edcb
  all threads:
  thread 6228 '': rip 0x00007ffc37963ec4 ntdll.dll+0xa3ec4 rsp 0x000000000168faa8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc378cb77f ntdll.dll+0xb77f
      0x00007ffc35f34f80 KERNEL32.DLL+0x14f80
      0x00007ffc3793edcb ntdll.dll
```
