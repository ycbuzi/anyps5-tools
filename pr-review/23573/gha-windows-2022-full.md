# #23573 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46755630874
head 4f921cdfe2 merged into main 7d3d015fee as 9dd1b8f73f; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 743s, failed targets 0; run 1: 99% tests passed, 41 tests failed out of 7501; run 2: 99% tests passed, 43 tests failed out of 7501
failing on main too: agc_pipeline_cache_mapped_stress video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text
failed in one of the two runs only (not counted): windows_file_writer_failure_text

## failure output
```
3996/7501 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   14.32 sec
          Start 4008: agc_shader_nested_sampler_snapshot_retry
3997/7501 Test #4006: agc_shader_registered_view_churn ..........................................................................................   Passed    0.22 sec
          Start 4009: agc_shader_nested_parent_scan_budget
3998/7501 Test #4009: agc_shader_nested_parent_scan_budget ......................................................................................   Passed    0.23 sec
          Start 4010: agc_shader_table_keep
3999/7501 Test #4008: agc_shader_nested_sampler_snapshot_retry ..................................................................................   Passed    0.38 sec
          Start 4011: agc_shader_table_snapshot_reuse
4000/7501 Test #4010: agc_shader_table_keep .....................................................................................................   Passed    0.10 sec
          Start 4012: agc_shader_region_merge
4001/7501 Test #4007: agc_shader_nested_snapshot_retry ..........................................................................................   Passed    0.65 sec
          Start 4013: agc_shader_table_snapshot_reuse_unmasked
4002/7501 Test #4011: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.23 sec
          Start 4014: agc_driver_image_table_vouched_lookups
4003/7501 Test #4014: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4015: agc_driver_image_table_vouch_queued_draws
4004/7501 Test #4015: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.01 sec
          Start 4016: agc_shader_type_zero_image_materialization
4005/7501 Test #4012: agc_shader_region_merge ...................................................................................................   Passed    0.20 sec
          Start 4017: agc_shader_frontend_pair
4006/7501 Test #4016: agc_shader_type_zero_image_materialization ................................................................................   Passed    0.11 sec
          Start 4018: agc_shader_quad_mask_no_demote
4007/7501 Test #4017: agc_shader_frontend_pair ..................................................................................................   Passed    0.10 sec
          Start 4019: agc_shader_spanned_shuffle_memory
4008/7501 Test #4013: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.25 sec
          Start 4020: agc_shader_frontend_pair_off
--
  62/7501 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.67 sec

          Start  864: title_run
  63/7501 Test  #221: conventions_debt_fragments ................................................................................................   Passed   19.56 sec
          Start 1157: test_thread_local_destructors
  64/7501 Test #1157: test_thread_local_destructors .............................................................................................   Passed    9.82 sec
          Start  379: pr_overlap_merge_bases
  65/7501 Test #6803: guest_raise_exception .....................................................................................................   Passed   14.42 sec
          Start 1158: test_thread_local_destructors_shard_1
  66/7501 Test  #864: title_run .................................................................................................................   Passed   14.63 sec
          Start   18: shader_cache_runtime_sources_shard_5
  67/7501 Test #1158: test_thread_local_destructors_shard_1 .....................................................................................   Passed    7.06 sec
          Start  219: conventions_unknown_nids
1524/7501 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 505 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff76dc16073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 3984
    #0 0x00007fff36581f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fff36582125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff5a69402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff5a5abb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007fff5ce7a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff76dc16073 file_streams_tests.exe+0x26073
    [rsp+0xb8] 0x00007fff5a5acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff76dc16073 file_streams_tests.exe+0x26073
    [rsp+0xe8] 0x00007fff3667a402 libc.prx+0x13a402
    [rsp+0x138] 0x00007fff3667a3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007fff366741ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff76dc16073 file_streams_tests.exe+0x26073
    [rsp+0x168] 0x00007ff76dc16073 file_streams_tests.exe+0x26073
    [rsp+0x178] 0x00007fff366854c3 libc.prx+0x1454c3
    [rsp+0x190] 0x00007ff76dc16073 file_streams_tests.exe+0x26073
    [rsp+0x278] 
```
