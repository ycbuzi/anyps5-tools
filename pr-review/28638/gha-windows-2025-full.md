# #28638 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46866128282
head 209118bc2c merged into main fc294cbbb5 as 534842e596; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 609s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7498; run 2: 99% tests passed, 2 tests failed out of 7498
failing on main too: none
new failures: agc_redundant_value_elimination agc_spirv_module

## failure output
```
3950/7498 Test #3960: agc_redundant_value_elimination ...........................................................................................***Failed    0.02 sec
[shader-disk-cache] D:\a\AnyPS5\AnyPS5\build\tests\shader_cache\53774de4d1c669df (source version 53774de4d1c669df, format 98)
  6 pure instructions repeat an earlier one in their block of the 1655-word module
a wave64 shader that reads one register in several float operations computes nothing twice in a block

          Start 3961: agc_reference_storage
3951/7498 Test #3961: agc_reference_storage .....................................................................................................   Passed    0.02 sec
          Start 3962: agc_relocation_runs
3952/7498 Test #3962: agc_relocation_runs .......................................................................................................   Passed    0.03 sec
          Start 3963: agc_runtime_switches
3953/7498 Test #3963: agc_runtime_switches ......................................................................................................   Passed    0.02 sec
          Start 3964: agc_runtime_switches_refused
3954/7498 Test #3964: agc_runtime_switches_refused ..............................................................................................   Passed    0.01 sec
          Start 3965: agc_runtime_switches_rotated
3955/7498 Test #3965: agc_runtime_switches_rotated ..............................................................................................   Passed    0.01 sec
          Start 3966: agc_sample_bit_descriptor
3956/7498 Test #3966: agc_sample_bit_descriptor .................................................................................................   Passed    0.03 sec
          Start 3967: agc_scalar_select_mask
3957/7498 Test #3967: agc_scalar_select_mask ....................................................................................................   Passed    0.02 sec
          Start 3968: agc_screenshot
3958/7498 Test #3939: agc_pipeline_cache_mapped_starved .........................................................................................   Passed    2.76 sec
          Start 3969: agc_screenshot_trigger
3959/7498 Test #3925: agc_pipeline_cache_allocation_worker ......................................................................................   Passed   10.06 sec
          Start 3970: agc_structurizer
3960/7498 Test #3968: agc_screenshot ............................................................................................................   Passed    4.17 sec
          Start 3971: agc_shader_control_flow
--
   1/7498 Test #3960: agc_redundant_value_elimination ...........................................................................................***Failed    0.03 sec
  6 pure instructions repeat an earlier one in their block of the 1655-word module
a wave64 shader that reads one register in several float operations computes nothing twice in a block

          Start 6934: guest_file_vector
   2/7498 Test #4049: agc_spirv_module ..........................................................................................................***Failed    0.04 sec
the specialized function does not have exactly its three live blocks (no literal names a dead id)
the specialized function does not have exactly its three live blocks (the OpTypeInt width and the LocalSize literals equal the dead ids)
2 check(s) failed

          Start 4357: guest_ces_wide
   3/7498 Test #4037: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start 4358: guest_ces_wide_module
4034/7498 Test #4049: agc_spirv_module ..........................................................................................................***Failed    0.04 sec
the specialized function does not have exactly its three live blocks (no literal names a dead id)
the specialized function does not have exactly its three live blocks (the OpTypeInt width and the LocalSize literals equal the dead ids)
2 check(s) failed

          Start 4050: agc_spirv_narrow_constant_store
4035/7498 Test #4050: agc_spirv_narrow_constant_store ...........................................................................................   Passed    0.06 sec
          Start 4051: agc_spirv_narrow_constant_store_full
4036/7498 Test #4038: agc_shader_replay_tool ....................................................................................................   Passed    0.42 sec
          Start 4052: agc_spirv_narrow_constant_store_none
4037/7498 Test #4051: agc_spirv_narrow_constant_store_full ......................................................................................   Passed    0.06 sec
          Start 4053: agc_spirv_subvector_loop_begin
4038/7498 Test #4052: agc_spirv_narrow_constant_store_none ......................................................................................   Passed    0.05 sec
          Start 4054: agc_split_table_call
4039/7498 Test #4053: agc_spirv_subvector_loop_begin ............................................................................................   Passed    0.04 sec
          Start 4055: agc_split_table_call_full
4040/7498 Test #4054: agc_split_table_call ......................................................................................................   Passed    0.07 sec
          Start 4056: agc_split_table_call_none
4041/7498 Test #4055: agc_split_table_call_full .................................................................................................   Passed    0.06 sec
          Start 4057: agc_stack_walk
4042/7498 Test #4057: agc_stack_walk ............................................................................................................   Passed    0.02 sec
          Start 4058: agc_subgroup_barrier
4043/7498 Test #4056: agc_split_table_call_none ..............................................
```
