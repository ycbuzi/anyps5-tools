# #19710 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48440307028
head 96f2d045f9 merged into main d17a5e5c03 as 81a77a1b63; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 1 in 3299s, failed targets 1; run 1: 99% tests passed, 1 tests failed out of 8407; run 2: 99% tests passed, 2 tests failed out of 8407
failing on main too: none
new failures: agc_shader_mode_register
failed in one of the two runs only (not counted): audio_out2_port_buffers

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/RdnaDecoder/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/ControlFlow/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/IntermediateRepresentation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Translation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Optimization/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/SpirvBackend/include -ID:/a/AnyPS5/AnyPS5/3rdparty/SPIRV-Headers/include -ID:/a/AnyPS5/AnyPS5/3rdparty/glslang -O3 -DNDEBUG -std=c++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -MF core\libs\prx\libSceAgcDriver\CMakeFiles\agc_shader_mode_register_tests.dir\tests\ShaderModeRegisters.cpp.obj.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp:618:6: error: too many initializers for 'std::__array_traits<main()::Check, 25>::_Type' {aka 'main()::Check [25]'}
  618 |     }};
      |      ^
[5944/12851] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/Graphics/src/GuestTextureResource.cpp.obj
[5945/12851] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shared_write_tests.dir/tests/SharedWrites.cpp.obj
[5946/12851] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/Graphics/src/TextureTiling.cpp.obj
```

## failure output
```
4728/8407 Test #4741: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 4743: agc_shader_replay_tool
4729/8407 Test #4734: agc_shader_memory .........................................................................................................   Passed    1.78 sec
          Start 4744: agc_shared_write
4730/8407 Test #4735: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.82 sec
          Start 4745: agc_shared_write_partial_collect
4731/8407 Test #4744: agc_shared_write ..........................................................................................................   Passed    0.27 sec
          Start 4746: agc_shared_write_partial_collect_two_pass
4732/8407 Test #4745: agc_shared_write_partial_collect ..........................................................................................   Passed    0.25 sec
          Start 4747: agc_snapshot_copy_failure
4733/8407 Test #4747: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 4748: agc_spirv_branch_targets
4734/8407 Test #4746: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.24 sec
          Start 4752: agc_spirv_failure_text
4735/8407 Test #4748: agc_spirv_branch_targets ..................................................................................................   Passed    0.22 sec
          Start 4753: agc_spirv_lds_atomic_lock
4736/8407 Test #4752: agc_spirv_failure_text ....................................................................................................   Passed    0.24 sec
          Start 4754: agc_spirv_module
4737/8407 Test #4753: agc_spirv_lds_atomic_lock .................................................................................................   Passed    0.24 sec
          Start 4755: agc_spirv_narrow_constant_store
4738/8407 Test #4743: agc_shader_replay_tool ....................................................................................................   Passed    1.33 sec
          Start 4756: agc_spirv_narrow_constant_store_full
4739/8407 Test #4755: agc_spirv_narrow_constant_store ...........................................................................................   Passed    0.20 sec
          Start 4757: agc_spirv_narrow_constant_store_none
4740/8407 Test #4754: agc_spirv_module ..........................................................................................................   Passed    0.27 sec
          Start 4758: agc_spirv_subvector_loop_begin
--
   1/8407 Test #4741: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 1071: public_headers
   2/8407 Test #1071: public_headers ............................................................................................................   Passed   10.49 sec
          Start 3848: agc_driver_pm4_replay
          Start 4742: agc_shader_replay_requests
          Start 7814: guest_file_vector_large_writes
          Start 7815: guest_file_vector_large_limits
   3/8407 Test #4742: agc_shader_replay_requests ................................................................................................   Passed    0.26 sec
          Start   30: pr_overlap_tools
   4/8407 Test #3848: agc_driver_pm4_replay .....................................................................................................   Passed    0.55 sec
          Start  959: frame_replay_compare
   5/8407 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   16.51 sec
          Start   43: progress_prs
5014/8407 Test #5015: audio_out2_port_buffers ...................................................................................................   Passed    4.08 sec
          Start 5033: audio_out_set_volume
5015/8407 Test #5033: audio_out_set_volume ......................................................................................................   Passed    0.15 sec
          Start 5034: guest_audio_out_outputs_bounds
5016/8407 Test #5032: audio_out2_context_handles ................................................................................................   Passed    0.45 sec
          Start 5035: guest_audio_out_volume_bounds
5017/8407 Test #5026: guest_audio_out ...........................................................................................................   Passed    1.53 sec
          Start 5036: guest_audio_out_port_bounds
5018/8407 Test #5035: guest_audio_out_volume_bounds .............................................................................................   Passed    0.18 sec
          Start 5037: guest_audio_out_system_state_output_time_bounds
5019/8407 Test #5036: guest_audio_out_port_bounds ...............................................................................................   Passed    0.23 sec
          Start 5038: guest_audio_propagation
5020/8407 Test #5034: guest_audio_out_outputs_bounds ............................................................................................   Passed    0.47 sec
          Start 5039: guest_audiosystem_value_slots
5021/8407 Test #5037: guest_audio_out_system_state_output_time_bounds ...........................................................................   Passed    0.30 sec
          Start 5040: guest_audiodec
5022/8407 Test #5039: guest_audiosystem_value_slots .............................................................................................   Passed    0.16 sec
          Start 5041: guest_audiodec_standard_exports
5023/8407 Test #5038: g
```
