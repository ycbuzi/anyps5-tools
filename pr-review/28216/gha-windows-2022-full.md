# #28216 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46239924030
head a104ba5cf1 merged into main 1f56d72520 as e7c1599edd; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1329s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7443; run 2: 99% tests passed, 4 tests failed out of 7443
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: scalar_scratch_load
failed in one of the two runs only (not counted): agc_gpu_trace_capacity_small guest_cpu_time_clocks

## failure output
```
3780/7443 Test #3787: agc_gpu_trace_capacity_small ..............................................................................................***Skipped   0.28 sec
          Start 3791: agc_guarded_memory_loads
3781/7443 Test #3788: agc_gpu_trace_capacity_large ..............................................................................................***Skipped   0.29 sec
          Start 3792: agc_guarded_memory_loads_coherent_atomic_loads
3782/7443 Test #3790: agc_guard_spans ...........................................................................................................   Passed    0.38 sec
          Start 3793: agc_handoff_spin
3783/7443 Test #3791: agc_guarded_memory_loads ..................................................................................................   Passed    0.28 sec
          Start 3794: agc_host_hdr
3784/7443 Test #3792: agc_guarded_memory_loads_coherent_atomic_loads ............................................................................   Passed    0.39 sec
          Start 3795: agc_host_import_retire
3785/7443 Test #3793: agc_handoff_spin ..........................................................................................................   Passed    0.29 sec
          Start 3796: agc_host_import_sparse
3786/7443 Test #3794: agc_host_hdr ..............................................................................................................   Passed    0.29 sec
          Start 3797: agc_host_import_retire_snapshot
3787/7443 Test #3796: agc_host_import_sparse ....................................................................................................***Skipped   0.12 sec
          Start 3798: agc_host_report
3788/7443 Test #3797: agc_host_import_retire_snapshot ...........................................................................................***Skipped   0.11 sec
          Start 3799: agc_host_report_vulkan
3789/7443 Test #3795: agc_host_import_retire ....................................................................................................   Passed    0.18 sec
          Start 3800: agc_image_memory
3790/7443 Test #3798: agc_host_report ...........................................................................................................   Passed    0.13 sec
          Start 3801: agc_image_memory_accounting
3791/7443 Test #3799: agc_host_report_vulkan ....................................................................................................   Passed    0.12 sec
          Start 3802: agc_indexed_indirect_patches
3792/7443 Test #3802: agc_indexed_indirect_patches ..............................................................................................   Passed    0.02 sec
          Start 3803: agc_integer_folding
--
7346/7443 Test #3787: agc_gpu_trace_capacity_small ..............................................................................................***Failed    0.32 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 492 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/VulkanDevice.cpp:1520 VulkanDevice] VulkanDevice constructor window=0000000000000000
skipped, no usable Vulkan device: Vulkan loader: Failed loading vulkan-1.dll: The specified module could not be found.
filesystem error: cannot remove: The system cannot find the file specified [C:\Users\RUNNER~1\AppData\Local\Temp\aps5-gpu-capacity-4464169472900]

          Start 3975: agc_driver_image_table_vouch_queued_draws
7347/7443 Test #3974: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.02 sec
          Start 4040: agc_worker_affinity
7348/7443 Test #3975: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.02 sec
          Start 4041: agc_worker_affinity_explicit
7349/7443 Test #3887: agc_performance_overlay ...................................................................................................***Skipped   0.15 sec
6637/7443 Test #6657: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.50 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff63fef18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2952
    #0 0x00007fffa9061f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fffa9062125 libc.prx+0x42125
    [rsp+0x28] 0x00007fffcd5a402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffcd34bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffcd34cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff63fef38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fffcfdf2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff63fef176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff63fef1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff63fef13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff63fef1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fffce994f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fffcfe1edcb nt
```
