# #26797 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47431875697
head f1bb5f8409 merged into main c1580d03da as b8f9ca0d54; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 753s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7657; run 2: 99% tests passed, 2 tests failed out of 7657
failing on main too: none
new failures: agc_shader_memory agc_shader_memory_coherent_atomic_loads

## failure output
```
4097/7657 Test #4106: agc_shader_memory .........................................................................................................***Failed    0.10 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 4109: agc_shader_layer_specialization_release
4098/7657 Test #4108: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.02 sec
          Start 4110: agc_shader_layer_specialization_kept
4099/7657 Test #4109: agc_shader_layer_specialization_release ...................................................................................   Passed    0.02 sec
          Start 4111: agc_shader_specialized_module_release
4100/7657 Test #4110: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.02 sec
          Start 4112: agc_shader_specialized_module_kept
4101/7657 Test #4111: agc_shader_specialized_module_release .....................................................................................   Passed    0.02 sec
          Start 4113: agc_shader_mode_register
4102/7657 Test #4112: agc_shader_specialized_module_kept ........................................................................................   Passed    0.02 sec
          Start 4115: agc_shader_replay_tool
4103/7657 Test #4115: agc_shader_replay_tool ....................................................................................................   Passed    0.35 sec
          Start 4116: agc_shared_write
4104/7657 Test #4116: agc_shared_write ..........................................................................................................   Passed    0.10 sec
          Start 4117: agc_shared_write_partial_collect
4105/7657 Test #4015: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   14.63 sec
          Start 4118: agc_shared_write_partial_collect_two_pass
4106/7657 Test #4117: agc_shared_write_partial_collect ..........................................................................................   Passed    0.04 sec
          Start 4119: agc_snapshot_copy_failure
4107/7657 Test #4119: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4120: agc_spirv_branch_targets
4108/7657 Test #4120: agc_spirv_branch_targets ..................................................................................................   Passed    0.03 sec
          Start 4124: agc_spirv_failure_text
--
   3/7657 Test #4106: agc_shader_memory .........................................................................................................***Failed    0.12 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 2990: agc_driver_graphics
   4/7657 Test #3341: agc_driver_pm4_replay .....................................................................................................   Passed    0.39 sec
          Start 2979: agc_graphics_profile_draw
   5/7657 Test #6914: guest_pthread_mutex_contention ............................................................................................   Passed   25.25 sec
          Start  241: rebase_verify_shard_2
   6/7657 Test #2979: agc_graphics_profile_draw .................................................................................................   Passed   31.42 sec
          Start   36: progress_prs
   7/7657 Test #2990: agc_driver_graphics .......................................................................................................   Passed   31.93 sec
          Start  190: performance_bisect
   8/7657 Test  #241: rebase_verify_shard_2 .....................................................................................................   Passed   17.37 sec
4096/7657 Test #4107: agc_shader_memory_coherent_atomic_loads ...................................................................................***Failed    0.09 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 4108: agc_shader_specialized_bda_abi_none
4097/7657 Test #4106: agc_shader_memory .........................................................................................................***Failed    0.10 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 4109: agc_shader_layer_specialization_release
4098/7657 Test #4108: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.02 sec
          Start 4110: agc_shader_layer_specialization_kept
4099/7657 Test #4109: agc_shader_layer_specialization_release ...................................................................................   Passed    0.02 sec
          Start 4111: agc_shader_specialized_module_release
4100/7657 Test #4110: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.02 sec
          Start 4112: agc_shader_specialized_module_kept
4101/7657 Test #4111: agc_shader_specialized_module_release .....................................................................................   Passed    0.02 sec
          Start 4113: agc_shader_mode_register
4102/7657 Test #4112: agc_shader_specialized_module_kept ........................................................................................   Passed    0.02 sec
          Start 4115: agc_shader_replay_tool
4103/7657 Test #4115: agc_shader_replay_tool ....................................................................................................   Passed    0.35 sec
          Sta
```
