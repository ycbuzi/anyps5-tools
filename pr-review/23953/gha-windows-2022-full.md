# #23953 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46901578171
head dc9555bb4e merged into main fc294cbbb5 as 5c739544b9; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 340s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7498; run 2: 99% tests passed, 4 tests failed out of 7498
failing on main too: agc_pipeline_cache_mapped_stress video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_kernel_sched_priority_affinity_bounds

## failure output
```
4026/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   13.76 sec
          Start 4039: agc_shared_write
4027/7498 Test #4038: agc_shader_replay_tool ....................................................................................................   Passed    0.21 sec
          Start 4040: agc_shared_write_partial_collect
4028/7498 Test #4040: agc_shared_write_partial_collect ..........................................................................................   Passed    0.13 sec
          Start 4041: agc_shared_write_partial_collect_two_pass
4029/7498 Test #4039: agc_shared_write ..........................................................................................................   Passed    0.15 sec
          Start 4042: agc_snapshot_copy_failure
4030/7498 Test #4042: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4043: agc_spirv_branch_targets
4031/7498 Test #4041: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.08 sec
          Start 4047: agc_spirv_failure_text
4032/7498 Test #4043: agc_spirv_branch_targets ..................................................................................................   Passed    0.12 sec
          Start 4048: agc_spirv_lds_atomic_lock
4033/7498 Test #4047: agc_spirv_failure_text ....................................................................................................   Passed    0.10 sec
          Start 4049: agc_spirv_module
4034/7498 Test #4048: agc_spirv_lds_atomic_lock .................................................................................................   Passed    0.12 sec
          Start 4050: agc_spirv_narrow_constant_store
4035/7498 Test #4049: agc_spirv_module ..........................................................................................................   Passed    0.13 sec
          Start 4051: agc_spirv_narrow_constant_store_full
4036/7498 Test #4050: agc_spirv_narrow_constant_store ...........................................................................................   Passed    0.14 sec
          Start 4052: agc_spirv_narrow_constant_store_none
4037/7498 Test #4051: agc_spirv_narrow_constant_store_full ......................................................................................   Passed    0.14 sec
          Start 4053: agc_spirv_subvector_loop_begin
4038/7498 Test #4052: agc_spirv_narrow_constant_store_none ......................................................................................   Passed    0.16 sec
          Start 4054: agc_split_table_call
--
  21/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.71 sec

          Start 1157: test_thread_local_destructors
  22/7498 Test #6800: guest_raise_exception .....................................................................................................   Passed   12.87 sec
          Start  367: pr_overlap_exports
  23/7498 Test  #360: agc_test_split ............................................................................................................   Passed   12.34 sec
          Start  878: test_executable_manifests
  24/7498 Test #1157: test_thread_local_destructors .............................................................................................   Passed    5.07 sec
          Start  300: vulkan_validation_gate_commands
  25/7498 Test  #221: conventions_debt_fragments ................................................................................................   Passed   12.13 sec
          Start 1158: test_thread_local_destructors_shard_1
  26/7498 Test  #367: pr_overlap_exports ........................................................................................................   Passed    9.40 sec
          Start 3247: agc_driver_pipeline_profile
7026/7498 Test #7058: guest_kernel_sched_priority_affinity_bounds ...............................................................................Exit code 0xc0000409***Exception:   0.09 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
Require failed at line 63
FATAL: abort() (SIGABRT) on thread 5200
    #0 0x00007ffd63001f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffd63002125 libc.prx+0x42125
    [rsp+0x18] 0x00007ffd6eba4388 libwinpthread-1.dll+0x4388
    [rsp+0x28] 0x00007ffd8823402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd885dbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffd885dcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6dbe8181b guest_kernel_sched_priority_affinity_bounds_tests.exe+0x181b
    [rsp+0x128] 0x00007ff6dbe895a8 guest_kernel_sched_priority_affinity_bounds_tests.exe+0x95a8
    [rsp+0x138] 0x00007ffd8ac12550 ntdll.dll+0x52550
    [rsp+0x1b8] 0x00007ffd8ac12550 ntdll.dll+0x52550
    [rsp+0x2b8] 0x00007ff6dbe8176b guest_kernel_sched_priority_affinity_bounds_tests.exe+0x176b
    [rsp+0x2c8] 0x00007ff6dbe81ab8 guest_kernel_sched_priority_affinity_bounds_tests.exe+0x1ab8
    [rsp+0x2f8] 0x00007ff6dbe813ba guest_kernel_sched_priority_affinity_bounds_tests.exe+0x13ba
    [rsp+0x398] 0x00007ff6dbe81080 guest_kernel_sched_priority_affinity_bounds_tests.exe+0x1080
    [rsp+0x3d8] 0x00007ffd88b44f80 KERNEL32.DLL+0x14f80
    [rsp+0x408] 0x00007ffd8ac3edcb ntdll.dll+0x7edcb
  all threads
```
