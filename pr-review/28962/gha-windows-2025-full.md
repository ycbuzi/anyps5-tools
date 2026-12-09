# #28962 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48338027875
head b86079a7a5 merged into main 2698753d4d as fe986dd7dd; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3947s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8380; run 2: 99% tests passed, 2 tests failed out of 8380
failing on main too: guest_software_version_missing
new failures: agc_pipeline_cache_mapped_stress
failed in one of the two runs only (not counted): guest_select

## failure output
```
4719/8380 Test #4590: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.03 sec

          Start 4737: agc_stack_walk
4720/8380 Test #4737: agc_stack_walk ............................................................................................................   Passed    0.03 sec
          Start 4738: agc_subgroup_barrier
4721/8380 Test #4735: agc_split_table_call_full .................................................................................................   Passed    0.11 sec
          Start 4739: agc_subgroup_clock
4722/8380 Test #4739: agc_subgroup_clock ........................................................................................................   Passed    0.02 sec
          Start 4740: agc_summary_cpu_time_window
4723/8380 Test #4738: agc_subgroup_barrier ......................................................................................................   Passed    0.05 sec
          Start 4741: agc_summary_cpu_time_interval
4724/8380 Test #4736: agc_split_table_call_none .................................................................................................   Passed    0.13 sec
          Start 4742: agc_summary_cpu_time_idle_worker
4725/8380 Test #4716: agc_shader_mode_register ..................................................................................................   Passed    1.72 sec
          Start 4743: agc_tessellation_factor_ring
4726/8380 Test #4743: agc_tessellation_factor_ring ..............................................................................................   Passed    0.03 sec
          Start 4744: agc_tessellation_lowering
4727/8380 Test #4742: agc_summary_cpu_time_idle_worker ..........................................................................................   Passed    0.40 sec
          Start 4745: agc_tessellation_pipeline_cache
4728/8380 Test #4745: agc_tessellation_pipeline_cache ...........................................................................................   Passed    0.02 sec
          Start 4746: agc_thread_priority
4729/8380 Test #4746: agc_thread_priority .......................................................................................................   Passed    0.04 sec
          Start 4747: agc_trace_file_append
4730/8380 Test #4740: agc_summary_cpu_time_window ...............................................................................................   Passed    0.75 sec
          Start 4748: agc_unit_flags_allocation_failure_empty
4731/8380 Test #4748: agc_unit_flags_allocation_failure_empty ...................................................................................   Passed    0.02 sec
--
   4/8380 Test #4590: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.03 sec

          Start  193: conventions_function_bodies_shard_3
   5/8380 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   28.20 sec
          Start 7787: guest_file_vector_large_writes
   6/8380 Test   #43: progress_prs ..............................................................................................................   Passed   30.61 sec
          Start  972: test_executable_manifests
   7/8380 Test  #203: performance_bisect ........................................................................................................   Passed   30.41 sec
          Start  957: frame_replay_compare
   8/8380 Test #7787: guest_file_vector_large_writes ............................................................................................   Passed   17.24 sec
          Start  390: pr_overlap_exports
   9/8380 Test  #193: conventions_function_bodies_shard_3 .......................................................................................   Passed   24.57 sec
          Start  234: conventions_debt_fragments
7691/8380 Test #7721: guest_select ..............................................................................................................   Passed    3.92 sec
          Start 7727: guest_recvmsg_memory
7692/8380 Test #7727: guest_recvmsg_memory ......................................................................................................   Passed    0.04 sec
          Start 7728: guest_sendmsg_memory
7693/8380 Test #7728: guest_sendmsg_memory ......................................................................................................   Passed    0.03 sec
          Start 7729: guest_kernel_socket_pair_bounds
7694/8380 Test #7729: guest_kernel_socket_pair_bounds ...........................................................................................   Passed    0.04 sec
          Start 7730: guest_kernel_app_archive_archive
7695/8380 Test #7730: guest_kernel_app_archive_archive ..........................................................................................   Passed    0.08 sec
          Start 7731: guest_kernel_app_archive_plain
7696/8380 Test #7731: guest_kernel_app_archive_plain ............................................................................................   Passed    0.05 sec
          Start 7732: guest_kernel_app_archive_mmap
7697/8380 Test #7726: guest_socket_pair .........................................................................................................   Passed    0.37 sec
          Start 7733: guest_kernel_app_archive_mmap-failure
7698/8380 Test #7733: guest_kernel_app_archive_mmap-failure .....................................................................................   Passed    0.06 sec
          Start 7734: guest_kernel_app_archive_mmap-damaged
7699/8380 Test #7732: guest_kernel_app_archive_mmap .............................................................................................   Passed    0.16 sec
          Start 7735: guest_
```
