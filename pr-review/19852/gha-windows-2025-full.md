# #19852 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45374328769
head ba8868d734 merged into main 0c2fee0b6f as 1e03fc4f3c; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 3681s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6875; run 2: 99% tests passed, 1 tests failed out of 6875
failing on main too: none
new failures: agc_shader_result_memo_ways_masked

## failure output
```
3613/6875 Test #3622: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.04 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3625: agc_shader_entry_lane_proof_budget
3614/6875 Test #3625: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.03 sec
          Start 3626: agc_shader_memory
3615/6875 Test #3623: agc_shader_layout_pair ....................................................................................................   Passed    0.07 sec
          Start 3627: agc_shader_memory_coherent_atomic_loads
3616/6875 Test #3624: agc_shader_layout_pair_off ................................................................................................   Passed    0.07 sec
          Start 3628: agc_shader_specialized_bda_abi_none
3617/6875 Test #3628: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.02 sec
          Start 3629: agc_shader_layer_specialization_release
3618/6875 Test #3629: agc_shader_layer_specialization_release ...................................................................................   Passed    0.02 sec
          Start 3630: agc_shader_mode_register
3619/6875 Test #3626: agc_shader_memory .........................................................................................................   Passed    1.09 sec
          Start 3632: agc_shader_replay_tool
3620/6875 Test #3627: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.08 sec
          Start 3633: agc_shared_write
3621/6875 Test #3633: agc_shared_write ..........................................................................................................   Passed    0.11 sec
          Start 3634: agc_shared_write_partial_collect
3622/6875 Test #3634: agc_shared_write_partial_collect ..........................................................................................   Passed    0.05 sec
          Start 3635: agc_shared_write_partial_collect_two_pass
3623/6875 Test #3635: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.06 sec
          Start 3636: agc_snapshot_copy_failure
3624/6875 Test #3636: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 3637: agc_spirv_branch_targets
--
   1/6875 Test #3622: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.04 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3940: guest_ces_wide
   2/6875 Test #3631: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start 2690: agc_graphics_profile_draw
   3/6875 Test #2985: agc_driver_pm4_replay .....................................................................................................   Passed    0.38 sec
          Start 2701: agc_driver_graphics
   4/6875 Test #2701: agc_driver_graphics .......................................................................................................   Passed   39.08 sec
          Start  219: test_registration
   5/6875 Test #2690: agc_graphics_profile_draw .................................................................................................   Passed   39.69 sec
          Start  231: rebase_verify_shard_2
   6/6875 Test  #231: rebase_verify_shard_2 .....................................................................................................   Passed   25.17 sec
```
