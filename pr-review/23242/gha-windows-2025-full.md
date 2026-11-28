# #23242 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45210292313
head 480a1ab6cc merged into main be3ef30cb4 as b05cec190e; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1420s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 6806; run 2: 99% tests passed, 3 tests failed out of 6806
failing on main too: none
new failures: agc_shader_result_memo_ways agc_shader_result_memo_ways_masked
failed in one of the two runs only (not counted): guest_sleep_wake

## failure output
```
3588/6806 Test #3598: agc_shader_result_memo_ways ...............................................................................................***Failed    0.02 sec
result memo ways: the 17th result in one set did not evict the least recently used entry

          Start 3600: agc_shader_layout_pair
3589/6806 Test #3599: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.02 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3601: agc_shader_layout_pair_off
3590/6806 Test #3600: agc_shader_layout_pair ....................................................................................................   Passed    0.05 sec
          Start 3602: agc_shader_entry_lane_proof_budget
3591/6806 Test #3601: agc_shader_layout_pair_off ................................................................................................   Passed    0.05 sec
          Start 3603: agc_shader_memory
3592/6806 Test #3602: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.02 sec
          Start 3604: agc_shader_memory_coherent_atomic_loads
3593/6806 Test #3522: agc_pipeline_cache_allocation_worker ......................................................................................   Passed   10.05 sec
          Start 3605: agc_shader_specialized_bda_abi_none
3594/6806 Test #3605: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.02 sec
          Start 3606: agc_shader_layer_specialization_release
3595/6806 Test #3606: agc_shader_layer_specialization_release ...................................................................................   Passed    0.02 sec
          Start 3607: agc_shader_mode_register
3596/6806 Test #3603: agc_shader_memory .........................................................................................................   Passed    0.86 sec
          Start 3609: agc_shader_replay_tool
3597/6806 Test #3604: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    0.87 sec
          Start 3610: agc_shared_write
3598/6806 Test #3610: agc_shared_write ..........................................................................................................   Passed    0.10 sec
          Start 3611: agc_shared_write_partial_collect
--
   1/6806 Test #3598: agc_shader_result_memo_ways ...............................................................................................***Failed    0.03 sec
result memo ways: the 17th result in one set did not evict the least recently used entry

          Start 3914: guest_ces_wide
   2/6806 Test #3599: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.03 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3915: guest_ces_wide_module
   3/6806 Test #3608: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start 1093: test_thread_local_destructors
   4/6806 Test #2963: agc_driver_pm4_replay .....................................................................................................   Passed    0.30 sec
          Start 2682: agc_driver_graphics
   5/6806 Test #1093: test_thread_local_destructors .............................................................................................   Passed   25.39 sec
3589/6806 Test #3599: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.02 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3601: agc_shader_layout_pair_off
3590/6806 Test #3600: agc_shader_layout_pair ....................................................................................................   Passed    0.05 sec
          Start 3602: agc_shader_entry_lane_proof_budget
3591/6806 Test #3601: agc_shader_layout_pair_off ................................................................................................   Passed    0.05 sec
          Start 3603: agc_shader_memory
3592/6806 Test #3602: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.02 sec
          Start 3604: agc_shader_memory_coherent_atomic_loads
3593/6806 Test #3522: agc_pipeline_cache_allocation_worker ......................................................................................   Passed   10.05 sec
          Start 3605: agc_shader_specialized_bda_abi_none
3594/6806 Test #3605: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.02 sec
          Start 3606: agc_shader_layer_specialization_release
3595/6806 Test #3606: agc_shader_layer_specialization_release ...................................................................................   Passed    0.02 sec
          Start 3607: agc_shader_mode_register
3596/6806 Test #3603: agc_shader_memory .........................................................................................................   Passed    0.86 sec
          Start 3609: agc_shader_replay_tool
3597/6806 Test #3604: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    0.87 sec
          Start 3610: agc_shared_write
3598/6806 Test #3610: agc_shared_write .....................................................................................................
```
