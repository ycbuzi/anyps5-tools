# #30031 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48563385535
head 94b3e21551 merged into main 3bfab9599a as 07b44731c2; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2287s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8436; run 2: 99% tests passed, 1 tests failed out of 8436
failing on main too: none
new failures: agc_pipeline_cache_mapped_stress

## failure output
```
4689/8436 Test #4630: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.03 sec

          Start 4703: agc_shader_bindless
4690/8436 Test #4703: agc_shader_bindless .......................................................................................................   Passed    0.40 sec
          Start 4704: agc_shader_table_binding_growth
4691/8436 Test #4704: agc_shader_table_binding_growth ...........................................................................................   Passed    0.11 sec
          Start 4705: agc_shader_table_resolution_growth
4692/8436 Test #4701: agc_shader_table_repeat_counter_on ........................................................................................   Passed    1.22 sec
          Start 4706: agc_shader_empty_table_resolution
4693/8436 Test #4705: agc_shader_table_resolution_growth ........................................................................................   Passed    0.11 sec
          Start 4707: agc_shader_shared_table_resolution
4694/8436 Test #4706: agc_shader_empty_table_resolution .........................................................................................   Passed    0.14 sec
          Start 4708: agc_shader_table_decode_memo_guest_mode
4695/8436 Test #4707: agc_shader_shared_table_resolution ........................................................................................   Passed    0.18 sec
          Start 4709: agc_shader_shared_table_resolution_inputs
4696/8436 Test #4708: agc_shader_table_decode_memo_guest_mode ...................................................................................   Passed    0.12 sec
          Start 4710: agc_shader_shared_table_resolution_inputs_verified
4697/8436 Test #4709: agc_shader_shared_table_resolution_inputs .................................................................................   Passed    0.15 sec
          Start 4711: agc_shader_selected_records_image_limit
4698/8436 Test #4710: agc_shader_shared_table_resolution_inputs_verified ........................................................................   Passed    0.17 sec
          Start 4712: agc_shader_selected_records_pair_limit
4699/8436 Test #4702: agc_shader_table_repeat_counter_off .......................................................................................   Passed    1.24 sec
          Start 4713: agc_shader_selected_records_direct_image_limit
4700/8436 Test #4712: agc_shader_selected_records_pair_limit ....................................................................................   Passed    0.29 sec
          Start 4714: agc_shader_selected_records_direct_pair_limit
4701/8436 Test #4714: agc_shader_selected_records_direct_pair_limit .............................................................................   Passed    0.25 sec
--
   5/8436 Test #4630: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.02 sec

          Start  203: performance_bisect
   6/8436 Test #7839: guest_file_vector_large_writes ............................................................................................   Passed   28.08 sec
          Start  965: frame_replay_compare
   7/8436 Test #7840: guest_file_vector_large_limits ............................................................................................   Passed   15.82 sec
          Start  193: conventions_function_bodies_shard_3
   8/8436 Test #7053: guest_savedata_event_callback .............................................................................................   Passed   19.37 sec
          Start 4625: agc_pipeline_cache_mapped_default
   9/8436 Test #4625: agc_pipeline_cache_mapped_default .........................................................................................   Passed    8.58 sec
          Start   36: progress_history
  10/8436 Test  #203: performance_bisect ........................................................................................................   Passed   23.12 sec
          Start 1459: prx_thread_local_destructors
```
