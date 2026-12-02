# #28617 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46801769580
head adfbb42107 merged into main 68d65e6b14 as 574b7a8911; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 729s, failed targets 0; run 1: 99% tests passed, 41 tests failed out of 7499; run 2: 99% tests passed, 44 tests failed out of 7499
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress guest_memory windows_file_writer_failure_text

## failure output
```
4001/7499 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   15.54 sec
          Start 4013: agc_shader_table_snapshot_reuse_unmasked
4002/7499 Test #4012: agc_shader_region_merge ...................................................................................................   Passed    0.17 sec
          Start 4014: agc_driver_image_table_vouched_lookups
4003/7499 Test #4014: agc_driver_image_table_vouched_lookups ....................................................................................***Skipped   0.01 sec
          Start 4015: agc_driver_image_table_vouch_queued_draws
4004/7499 Test #4015: agc_driver_image_table_vouch_queued_draws .................................................................................***Skipped   0.01 sec
          Start 4016: agc_shader_type_zero_image_materialization
4005/7499 Test #4011: agc_shader_table_snapshot_reuse ...........................................................................................   Passed    0.20 sec
          Start 4017: agc_shader_frontend_pair
4006/7499 Test #4016: agc_shader_type_zero_image_materialization ................................................................................   Passed    0.10 sec
          Start 4018: agc_shader_quad_mask_no_demote
4007/7499 Test #4017: agc_shader_frontend_pair ..................................................................................................   Passed    0.11 sec
          Start 4019: agc_shader_spanned_shuffle_memory
4008/7499 Test #4013: agc_shader_table_snapshot_reuse_unmasked ..................................................................................   Passed    0.24 sec
          Start 4020: agc_shader_frontend_pair_off
4009/7499 Test #4018: agc_shader_quad_mask_no_demote ............................................................................................   Passed    0.11 sec
          Start 4021: agc_shader_result_memo_budget
4010/7499 Test #4019: agc_shader_spanned_shuffle_memory .........................................................................................   Passed    0.18 sec
          Start 4022: agc_shader_result_memo_budget_threads
4011/7499 Test #4021: agc_shader_result_memo_budget .............................................................................................   Passed    0.10 sec
          Start 4023: agc_shader_result_memo_budget_masked
4012/7499 Test #4020: agc_shader_frontend_pair_off ..............................................................................................   Passed    0.11 sec
          Start 4024: agc_shader_result_memo_ways
4013/7499 Test #4024: agc_shader_result_memo_ways ...............................................................................................   Passed    0.09 sec
          Start 4025: agc_shader_result_memo_ways_masked
--
  61/7499 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.65 sec

          Start 1157: test_thread_local_destructors
  62/7499 Test  #221: conventions_debt_fragments ................................................................................................   Passed   16.47 sec
          Start  864: title_run
  63/7499 Test  #367: pr_overlap_exports ........................................................................................................   Passed   14.42 sec
          Start  379: pr_overlap_merge_bases
  64/7499 Test #1157: test_thread_local_destructors .............................................................................................   Passed    7.26 sec
          Start 6801: guest_raise_exception
  65/7499 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   11.52 sec
          Start 1158: test_thread_local_destructors_shard_1
  66/7499 Test  #864: title_run .................................................................................................................   Passed   15.35 sec
          Start  219: conventions_unknown_nids
1525/7499 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.45 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff6f71a6073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 4468
    #0 0x00007ffb92c21f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb92c22125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffbb6b1402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbb68cbb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffbb921a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff6f71a6073 file_streams_tests.exe+0x26073
    [rsp+0xb8] 0x00007ffbb68ccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff6f71a6073 file_streams_tests.exe+0x26073
    [rsp+0xe8] 0x00007ffb92d1a402 libc.prx+0x13a402
    [rsp+0x138] 0x00007ffb92d1a3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007ffb92d141ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff6f71a6073 file_streams_tests.exe+0x26073
    [rsp+0x168] 0x00007ff6f71a6073 file_streams_tests.exe+0x26073
    [rsp+0x178] 0x00007ffb92d254c3 libc.prx+0x1454c3
    [rsp+0x190] 0x00007ff6f71a6073 file_streams_tests.exe+0x26073
    [rsp+0x278] 0x0
```
