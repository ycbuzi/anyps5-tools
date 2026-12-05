# #29118 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47504834988
head aa19e12856 merged into main 70bfbe506e as 2e248b3958; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 1 in 1198s, failed targets 1; run 1: 99% tests passed, 45 tests failed out of 7713; run 2: 99% tests passed, 46 tests failed out of 7713
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_shader_bindless agc_shader_descriptor_phis agc_shader_empty_table_resolution agc_shader_entry_lane_proof_budget agc_shader_frontend_pair agc_shader_frontend_pair_off agc_shader_image_limits_mixed agc_shader_image_limits_refusals agc_shader_image_limits_table agc_shader_layer_specialization_kept agc_shader_layer_specialization_release agc_shader_layout_pair agc_shader_layout_pair_off agc_shader_memory agc_shader_memory_coherent_atomic_loads agc_shader_nested_parent_scan_budget agc_shader_nested_sampler_snapshot_retry agc_shader_nested_snapshot_retry agc_shader_quad_mask_no_demote agc_shader_region_merge agc_shader_registered_view_churn agc_shader_result_memo_budget agc_shader_result_memo_budget_masked agc_shader_result_memo_budget_threads agc_shader_result_memo_ways agc_shader_result_memo_ways_masked agc_shader_sampler_limits agc_shader_selected_records_direct_image_limit agc_shader_selected_records_direct_pair_limit agc_shader_selected_records_image_limit agc_shader_selected_records_pair_limit agc_shader_shared_table_resolution agc_shader_spanned_shuffle_memory agc_shader_specialized_bda_abi_none agc_shader_specialized_module_kept agc_shader_specialized_module_release agc_shader_srt_read_patching agc_shader_table_binding_growth agc_shader_table_keep agc_shader_table_resolution_growth agc_shader_table_snapshot_reuse agc_shader_table_snapshot_reuse_unmasked agc_shader_type_zero_image_materialization
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/Vulkan-Headers/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/RdnaDecoder/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/ControlFlow/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/IntermediateRepresentation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Translation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Optimization/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/SpirvBackend/include -ID:/a/AnyPS5/AnyPS5/3rdparty/SPIRV-Headers/include -ID:/a/AnyPS5/AnyPS5/3rdparty/glslang -O3 -DNDEBUG -std=c++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj -MF core\libs\prx\libSceAgcDriver\CMakeFiles\agc_shader_memory_tests.dir\tests\ShaderMemory.cpp.obj.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp: In function 'void {anonymous}::verifyBindlessHeapLowering()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp:7228:86: error: no match for 'operator[]' (operand types are 'const ShaderRecompiler::BindlessImageAbi::TableUses' and 'int')
 7228 |     require(!reg.uses.empty() && ResourceMaterializer::FindBindlessInterface(reg.uses[0].interfaceId) != nullptr, "bindless heap lowering: bindless table use interfaceId is missing or unregistered");
      |                                                                                      ^
[6539/13140] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_snapshot_copy_failure_tests.dir/tests/AllocationFailure.cpp.obj
[6540/13140] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_snapshot_copy_failure_tests.dir/tests/SnapshotCopyFailure.cpp.obj
[6541/13140] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_replay_requests_tests.dir/tests/ShaderReplayRequests.cpp.obj
```

## failure output
```
4246/7713 Test #4063: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   22.06 sec
          Start 4262: vector_mad_legacy
4247/7713 Test #4259: vector_constant_factor_tininess ...........................................................................................   Passed    0.09 sec
          Start 4263: vector_min_max_med16
4248/7713 Test #4260: vector_fused_multiply_add .................................................................................................   Passed    0.09 sec
          Start 4264: wave32_wide_subgroup
4249/7713 Test #4261: vector_half_double_output_modifiers .......................................................................................   Passed    0.09 sec
          Start 4265: agc_shader_prebuilt_discovery_plain
4250/7713 Test #4262: vector_mad_legacy .........................................................................................................   Passed    0.09 sec
          Start 4266: agc_shader_prebuilt_discovery_relative
4251/7713 Test #4263: vector_min_max_med16 ......................................................................................................   Passed    0.18 sec
          Start 4267: agc_shader_prebuilt_discovery_plain-long
4252/7713 Test #4264: wave32_wide_subgroup ......................................................................................................   Passed    0.18 sec
          Start 4268: agc_shader_prebuilt_discovery_extended
4253/7713 Test #4265: agc_shader_prebuilt_discovery_plain .......................................................................................   Passed    1.91 sec
          Start 4269: agc_shader_prebuilt_discovery_extended-forward
4254/7713 Test #4266: agc_shader_prebuilt_discovery_relative ....................................................................................   Passed    2.00 sec
          Start 4270: agc_shader_prebuilt_discovery_device
4255/7713 Test #4267: agc_shader_prebuilt_discovery_plain-long ..................................................................................   Passed    1.93 sec
          Start 4271: agc_shader_prebuilt_discovery_extended-long
4256/7713 Test #4268: agc_shader_prebuilt_discovery_extended ....................................................................................   Passed    1.92 sec
          Start 4272: agc_driver_depth_expand_out_of_place_inline
4257/7713 Test #4272: agc_driver_depth_expand_out_of_place_inline ...............................................................................***Skipped   0.01 sec
          Start 4273: agc_driver_split_table_call_driver_gpu_rounds
4258/7713 Test #4273: agc_driver_split_table_call_driver_gpu_rounds .............................................................................***Skipped   0.01 sec
          Start 4274: agc_driver_split_table_call_driver_cpu_rounds
--
  54/7713 Test #4063: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.22 sec

          Start 1171: prx_thread_local_destructors
  55/7713 Test #1171: prx_thread_local_destructors ..............................................................................................   Passed    6.55 sec
          Start  245: rebase_verify_shard_1
  56/7713 Test  #195: performance_bisect ........................................................................................................   Passed   23.44 sec
          Start  365: agc_test_split
  57/7713 Test  #182: conventions_function_bodies ...............................................................................................   Passed   19.29 sec
          Start  892: test_executable_manifests
  58/7713 Test  #246: rebase_verify_shard_2 .....................................................................................................   Passed   19.42 sec
          Start 6387: guest_savedata_event_callback
  59/7713 Test  #892: test_executable_manifests .................................................................................................   Passed   13.69 sec
          Start 4459: guest_avplayer
4105/7713 Test #4116: agc_shader_bindless .......................................................................................................***Not Run   0.00 sec
          Start 4117: agc_shader_table_binding_growth
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Release/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Release/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Debug/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Debug/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/MinSizeRel/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/MinSizeRel/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/RelWithDebInfo/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/RelWithDebInfo/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Deployment/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Deployment/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Development/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/Development/agc_shader_memory_tests.exe.exe
Unable to find executable: D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
4106/7713 Test #4117: agc_shader_table_binding_growth ...........................................................................................***Not Run   0.00 sec
          Start 4118: agc_shader_table_resolution_growth
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_me
```
