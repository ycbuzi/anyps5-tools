# #28499 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46801769580
head 3d8d8e90fe merged into main 68d65e6b14 as 1dbfabd46a; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 468s, failed targets 0; run 1: 99% tests passed, 42 tests failed out of 7498; run 2: 99% tests passed, 43 tests failed out of 7498
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress guest_kernel_sys_ksem windows_file_writer_failure_text

## failure output
```
4034/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   19.16 sec
          Start 4050: agc_spirv_narrow_constant_store
4035/7498 Test #4049: agc_spirv_module ..........................................................................................................   Passed    0.08 sec
          Start 4051: agc_spirv_narrow_constant_store_full
4036/7498 Test #4050: agc_spirv_narrow_constant_store ...........................................................................................   Passed    0.12 sec
          Start 4052: agc_spirv_narrow_constant_store_none
4037/7498 Test #3980: agc_shader_disk_cache .....................................................................................................   Passed    7.77 sec
          Start 4053: agc_spirv_subvector_loop_begin
4038/7498 Test #4052: agc_spirv_narrow_constant_store_none ......................................................................................   Passed    0.12 sec
          Start 4054: agc_split_table_call
4039/7498 Test #4051: agc_spirv_narrow_constant_store_full ......................................................................................   Passed    0.19 sec
          Start 4055: agc_split_table_call_full
4040/7498 Test #4053: agc_spirv_subvector_loop_begin ............................................................................................   Passed    0.18 sec
          Start 4056: agc_split_table_call_none
4041/7498 Test #4055: agc_split_table_call_full .................................................................................................   Passed    0.12 sec
          Start 4057: agc_stack_walk
4042/7498 Test #4036: agc_shader_mode_register ..................................................................................................   Passed    1.59 sec
          Start 4058: agc_subgroup_barrier
4043/7498 Test #4054: agc_split_table_call ......................................................................................................   Passed    0.22 sec
          Start 4059: agc_subgroup_clock
4044/7498 Test #4059: agc_subgroup_clock ........................................................................................................   Passed    0.01 sec
          Start 4060: agc_tessellation_factor_ring
4045/7498 Test #4057: agc_stack_walk ............................................................................................................   Passed    0.09 sec
          Start 4061: agc_tessellation_lowering
4046/7498 Test #4056: agc_split_table_call_none .................................................................................................   Passed    0.21 sec
          Start 4062: agc_tessellation_pipeline_cache
--
  57/7498 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.06 sec

          Start  240: rebase_verify_shard_1
  58/7498 Test  #177: conventions_function_bodies ...............................................................................................   Passed   20.91 sec
          Start 1157: test_thread_local_destructors
  59/7498 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   14.24 sec
          Start  221: conventions_debt_fragments
  60/7498 Test #1157: test_thread_local_destructors .............................................................................................   Passed    7.30 sec
          Start  382: pr_overlap_names
  61/7498 Test  #240: rebase_verify_shard_1 .....................................................................................................   Passed   19.17 sec
          Start 1156: prx_thread_local_destructors
  62/7498 Test  #221: conventions_debt_fragments ................................................................................................   Passed   14.62 sec
          Start  878: test_executable_manifests
1527/7498 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff749506073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 2580
    #0 0x00007ff8d7891f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ff8d7892125 libc.prx+0x42125
    [rsp+0x28] 0x00007ff8fc4f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8fc89bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ff8fed5a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff749506073 file_streams_tests.exe+0x26073
    [rsp+0xb8] 0x00007ff8fc89cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff749506073 file_streams_tests.exe+0x26073
    [rsp+0xe8] 0x00007ff8d798a402 libc.prx+0x13a402
    [rsp+0x138] 0x00007ff8d798a3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007ff8d79841ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff749506073 file_streams_tests.exe+0x26073
    [rsp+0x168] 0x00007ff749506073 file_streams_tests.exe+0x26073
    [rsp+0x178] 0x00007ff8d79954c3 libc.prx+0x1454c3
    [rsp+0x190] 0x00007ff749506073 file_streams_tests.exe+0x26073
    [rsp+0x278] 0x00007ff8d7996a4e libc.prx+0x146a4e
--
   7/7498 Test #1517: file_streams .........................
```
