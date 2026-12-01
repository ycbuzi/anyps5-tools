# #28323 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46742393972
head 25192c27c0 merged into main 6a1b7a1920 as fd4c4cdd21; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 387s, failed targets 0; run 1: 99% tests passed, 41 tests failed out of 7496; run 2: 99% tests passed, 44 tests failed out of 7496
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text
failed in one of the two runs only (not counted): agc_gpu_trace_capacity_small guest_timed_join_import_libkernel_web windows_file_writer_failure_text

## failure output
```
3802/7496 Test #3811: agc_gpu_trace_capacity_small ..............................................................................................***Skipped   0.13 sec
          Start 3813: agc_graphics_pipeline_library
3803/7496 Test #3813: agc_graphics_pipeline_library .............................................................................................   Passed    0.01 sec
          Start 3814: agc_guard_spans
3804/7496 Test #3812: agc_gpu_trace_capacity_large ..............................................................................................***Skipped   0.14 sec
          Start 3815: agc_guarded_memory_loads
3805/7496 Test #3815: agc_guarded_memory_loads ..................................................................................................   Passed    0.11 sec
          Start 3816: agc_guarded_memory_loads_coherent_atomic_loads
3806/7496 Test #3814: agc_guard_spans ...........................................................................................................   Passed    0.14 sec
          Start 3817: agc_handoff_spin
3807/7496 Test #3816: agc_guarded_memory_loads_coherent_atomic_loads ............................................................................   Passed    0.11 sec
          Start 3818: agc_host_hdr
3808/7496 Test #3817: agc_handoff_spin ..........................................................................................................   Passed    0.11 sec
          Start 3819: agc_host_import_retire
3809/7496 Test #3245: agc_driver_pipeline_profile ...............................................................................................   Passed   10.18 sec
3810/7496 Test #3818: agc_host_hdr ..............................................................................................................   Passed    0.08 sec
          Start 3820: agc_host_import_sparse
          Start 3821: agc_host_import_retire_snapshot
3811/7496 Test #3819: agc_host_import_retire ....................................................................................................   Passed    0.09 sec
          Start 3822: agc_host_report
3812/7496 Test #3820: agc_host_import_sparse ....................................................................................................***Skipped   0.06 sec
          Start 3823: agc_host_report_vulkan
3813/7496 Test #3821: agc_host_import_retire_snapshot ...........................................................................................***Skipped   0.06 sec
          Start 3824: agc_image_memory
3814/7496 Test #3822: agc_host_report ...........................................................................................................   Passed    0.06 sec
          Start 3825: agc_image_memory_accounting
--
7335/7496 Test #3811: agc_gpu_trace_capacity_small ..............................................................................................***Failed    0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/VulkanDevice.cpp:1524 VulkanDevice] VulkanDevice constructor window=0000000000000000
skipped, no usable Vulkan device: Vulkan loader: Failed loading vulkan-1.dll: The specified module could not be found.
filesystem error: cannot remove: The system cannot find the file specified [C:\Users\RUNNER~1\AppData\Local\Temp\aps5-gpu-capacity-2329050834200]

          Start 4078: agc_worker_affinity
          Start 4079: agc_worker_affinity_explicit
7336/7496 Test #4013: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.01 sec
          Start 4145: agc_driver_depth_expand_out_of_place_inline
7337/7496 Test #4145: agc_driver_depth_expand_out_of_place_inline ...............................................................................***Skipped   0.01 sec
          Start 4146: agc_driver_split_table_call_driver_gpu_rounds
1526/7496 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.33 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff646156073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 7436
    #0 0x00007ffd05c81f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffd05c82125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd2db6402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd2da7bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffd3011a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff646156073 file_streams_tests.exe+0x26073
    [rsp+0xb8] 0x00007ffd2da7cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff646156073 file_streams_tests.exe+0x26073
    [rsp+0xe8] 0x00007ffd05d7a402 libc.prx+0x13a402
    [rsp+0x138] 0x00007ffd05d7a3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007ffd05d741ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff646156073 file_streams_tests.exe+0x26073
    [rsp+0x168] 0x00007ff646156073 file_streams_tests.exe+0x26073
    [rsp+0x178] 0x00007ffd05d
```
