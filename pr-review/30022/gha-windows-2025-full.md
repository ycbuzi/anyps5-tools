# #30022 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48537095255
head ca6a533610 merged into main 1a566853b6 as 429bb69391; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3455s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8431; run 2: 99% tests passed, 1 tests failed out of 8431
failing on main too: none
new failures: agc_pipeline_cache_mapped_stress

## failure output
```
4777/8431 Test #4628: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.91 sec

          Start 4795: agc_vertex_layer_export
4778/8431 Test #4794: agc_vertex_input_validation ...............................................................................................   Passed    0.11 sec
          Start 4796: agc_vop1_control_decode
4779/8431 Test #4795: agc_vertex_layer_export ...................................................................................................   Passed    0.02 sec
          Start 4797: agc_vop1_sdwa_move_decode
4780/8431 Test #4796: agc_vop1_control_decode ...................................................................................................   Passed    0.02 sec
          Start 4798: agc_vop2_encoding_decode
4781/8431 Test #4797: agc_vop1_sdwa_move_decode .................................................................................................   Passed    0.02 sec
          Start 4799: agc_vop3_interp_decode
4782/8431 Test #4798: agc_vop2_encoding_decode ..................................................................................................   Passed    0.02 sec
          Start 4800: agc_wave_control_decode
4783/8431 Test #4799: agc_vop3_interp_decode ....................................................................................................   Passed    0.02 sec
          Start 4801: agc_worker_affinity
4784/8431 Test #4801: agc_worker_affinity .......................................................................................................***Skipped   0.02 sec
          Start 4802: agc_worker_affinity_explicit
4785/8431 Test #4800: agc_wave_control_decode ...................................................................................................   Passed    0.04 sec
          Start 4803: agc_worker_sampler_default
4786/8431 Test #4802: agc_worker_affinity_explicit ..............................................................................................***Skipped   0.01 sec
          Start 4804: agc_worker_sampler_selected
4787/8431 Test #4779: agc_summary_cpu_time_interval .............................................................................................   Passed    2.48 sec
          Start 4805: agc_worker_sampler_unselected
4788/8431 Test #4803: agc_worker_sampler_default ................................................................................................   Passed    0.23 sec
4789/8431 Test #4804: agc_worker_sampler_selected ...............................................................................................   Passed    0.22 sec
          Start 4806: agc_worker_sampler_process
--
   4/8431 Test #4628: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.12 sec

          Start  203: performance_bisect
   5/8431 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   25.17 sec
          Start  392: pr_overlap_exports
   6/8431 Test   #43: progress_prs ..............................................................................................................   Passed   26.23 sec
          Start  408: pr_overlap_merge_bases
   7/8431 Test #7836: guest_file_vector_large_limits ............................................................................................   Passed   12.71 sec
          Start  964: frame_replay_compare
   8/8431 Test  #392: pr_overlap_exports ........................................................................................................   Passed   15.64 sec
          Start 5211: guest_system_font
   9/8431 Test #5211: guest_system_font .........................................................................................................   Passed    0.22 sec
          Start  193: conventions_function_bodies_shard_3
```
