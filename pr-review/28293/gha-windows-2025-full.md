# #28293 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48360778954
head dc0e1181a5 merged into main f863b89695 as 7e6807ab4e; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1441s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8400; run 2: 99% tests passed, 2 tests failed out of 8400
failing on main too: guest_software_version_missing
new failures: agc_pipeline_cache_mapped_stress
failed in one of the two runs only (not counted): guest_relative_sleep

## failure output
```
4758/8400 Test #4611: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.25 sec

          Start 4776: agc_vertex_input
4759/8400 Test #4775: agc_vertex_barrier ........................................................................................................   Passed    0.02 sec
          Start 4777: agc_vertex_input_validation
4760/8400 Test #4777: agc_vertex_input_validation ...............................................................................................   Passed    0.10 sec
          Start 4778: agc_vertex_layer_export
4761/8400 Test #4778: agc_vertex_layer_export ...................................................................................................   Passed    0.02 sec
          Start 4779: agc_vop1_control_decode
4762/8400 Test #4779: agc_vop1_control_decode ...................................................................................................   Passed    0.02 sec
          Start 4780: agc_vop1_sdwa_move_decode
4763/8400 Test #4780: agc_vop1_sdwa_move_decode .................................................................................................   Passed    0.02 sec
          Start 4781: agc_vop2_encoding_decode
4764/8400 Test #4781: agc_vop2_encoding_decode ..................................................................................................   Passed    0.03 sec
          Start 4782: agc_vop3_interp_decode
4765/8400 Test #4782: agc_vop3_interp_decode ....................................................................................................   Passed    0.02 sec
          Start 4783: agc_wave_control_decode
4766/8400 Test #4783: agc_wave_control_decode ...................................................................................................   Passed    0.03 sec
          Start 4784: agc_worker_affinity
4767/8400 Test #4784: agc_worker_affinity .......................................................................................................***Skipped   0.02 sec
          Start 4785: agc_worker_affinity_explicit
4768/8400 Test #4785: agc_worker_affinity_explicit ..............................................................................................***Skipped   0.01 sec
          Start 4786: agc_worker_sampler_default
4769/8400 Test #4786: agc_worker_sampler_default ................................................................................................   Passed    0.23 sec
          Start 4787: agc_worker_sampler_selected
4770/8400 Test #4787: agc_worker_sampler_selected ...............................................................................................   Passed    0.22 sec
--
   5/8400 Test #4611: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.08 sec

          Start  390: pr_overlap_exports
   6/8400 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   28.28 sec
          Start 7808: guest_file_vector_large_limits
   7/8400 Test   #43: progress_prs ..............................................................................................................   Passed   30.50 sec
          Start  193: conventions_function_bodies_shard_3
   8/8400 Test #7808: guest_file_vector_large_limits ............................................................................................   Passed   12.55 sec
          Start  406: pr_overlap_merge_bases
   9/8400 Test  #390: pr_overlap_exports ........................................................................................................   Passed   17.83 sec
          Start  957: frame_replay_compare
  10/8400 Test  #203: performance_bisect ........................................................................................................   Passed   25.47 sec
          Start  972: test_executable_manifests
5915/8400 Test #5931: guest_relative_sleep ......................................................................................................   Passed    0.16 sec
          Start 5937: guest_libc_internal_deleting_destructors
5916/8400 Test #5935: guest_libc_internal_exception_virtuals ....................................................................................   Passed    0.04 sec
          Start 5938: guest_libc_internal_libc_forwards
5917/8400 Test #5936: guest_libc_internal_exception_destructors .................................................................................   Passed    0.04 sec
          Start 5939: guest_libc_internal_atomic_wait_deadline
5918/8400 Test #5937: guest_libc_internal_deleting_destructors ..................................................................................   Passed    0.04 sec
          Start 5940: guest_libc_internal_unversioned_filesystem
5919/8400 Test #5938: guest_libc_internal_libc_forwards .........................................................................................   Passed    0.04 sec
          Start 5941: guest_libc_internal_significand
5920/8400 Test #5941: guest_libc_internal_significand ...........................................................................................   Passed    0.03 sec
          Start 5942: guest_libc_internal_scaled_hypot
5921/8400 Test #5940: guest_libc_internal_unversioned_filesystem ................................................................................   Passed    0.06 sec
          Start 5943: guest_libc_internal_extended_precision
5922/8400 Test #5942: guest_libc_internal_scaled_hypot ..........................................................................................   Passed    0.04 sec
          Start 5944: guest_libc_internal_locale_objects
5923/8400 Test #5944: guest_libc_internal_locale_objects ........................................................................................   Passed    0.04 se
```
