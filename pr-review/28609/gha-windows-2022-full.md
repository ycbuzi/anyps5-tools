# #28609 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46818512317
head 102740b80c merged into main 68d65e6b14 as 7579897e59; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 674s, failed targets 0; run 1: 99% tests passed, 41 tests failed out of 7509; run 2: 99% tests passed, 43 tests failed out of 7509
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress windows_file_writer_failure_text

## failure output
```
4019/7509 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   18.78 sec
          Start 4031: agc_shader_specialized_bda_abi_none
4020/7509 Test #4031: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.09 sec
          Start 4032: agc_shader_layer_specialization_release
4021/7509 Test #4032: agc_shader_layer_specialization_release ...................................................................................   Passed    0.18 sec
          Start 4033: agc_shader_layer_specialization_kept
4022/7509 Test #4033: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.09 sec
          Start 4034: agc_shader_specialized_module_release
4023/7509 Test #4034: agc_shader_specialized_module_release .....................................................................................   Passed    0.18 sec
          Start 4035: agc_shader_specialized_module_kept
4024/7509 Test #4029: agc_shader_memory .........................................................................................................   Passed    1.02 sec
          Start 4036: agc_shader_mode_register
4025/7509 Test #4035: agc_shader_specialized_module_kept ........................................................................................   Passed    0.09 sec
          Start 4038: agc_shader_replay_tool
4026/7509 Test #4030: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.10 sec
          Start 4039: agc_shared_write
4027/7509 Test #4039: agc_shared_write ..........................................................................................................   Passed    0.22 sec
          Start 4040: agc_shared_write_partial_collect
4028/7509 Test #4038: agc_shader_replay_tool ....................................................................................................   Passed    0.30 sec
          Start 4041: agc_shared_write_partial_collect_two_pass
4029/7509 Test #4040: agc_shared_write_partial_collect ..........................................................................................   Passed    0.09 sec
          Start 4042: agc_snapshot_copy_failure
4030/7509 Test #4042: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4043: agc_spirv_branch_targets
4031/7509 Test #4041: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.10 sec
          Start 4047: agc_spirv_failure_text
--
  54/7509 Test #3938: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  26.95 sec

          Start  360: agc_test_split
  55/7509 Test  #190: performance_bisect ........................................................................................................   Passed   21.88 sec
          Start  878: test_executable_manifests
  56/7509 Test  #240: rebase_verify_shard_1 .....................................................................................................   Passed   18.30 sec
          Start 4331: guest_avplayer
  57/7509 Test  #360: agc_test_split ............................................................................................................   Passed   11.51 sec
          Start 6667: guest_sandbox_certificate_race
  58/7509 Test  #878: test_executable_manifests .................................................................................................   Passed   17.46 sec
          Start  221: conventions_debt_fragments
  59/7509 Test #6667: guest_sandbox_certificate_race ............................................................................................   Passed   14.79 sec
          Start 1156: prx_thread_local_destructors
1524/7509 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff6d1496073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 760
    #0 0x00007ffc6d801f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc6d802125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc9037402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc9098bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffc92bba8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff6d1496073 file_streams_tests.exe+0x26073
    [rsp+0xb8] 0x00007ffc9098cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff6d1496073 file_streams_tests.exe+0x26073
    [rsp+0xe8] 0x00007ffc6d8fa402 libc.prx+0x13a402
    [rsp+0x138] 0x00007ffc6d8fa3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007ffc6d8f41ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff6d1496073 file_streams_tests.exe+0x26073
    [rsp+0x168] 0x00007ff6d1496073 file_streams_tests.exe+0x26073
    [rsp+0x178] 0x00007ffc6d9054c3 libc.prx+0x1454c3
    [rsp+0x190] 0x00007ff6d1496073 file_streams_tests.exe+0x26073
    [rsp+0x278] 0x00007ffc6d906a4e libc.prx+0x146a4e
--
  10/7509 Test #1517:
```
