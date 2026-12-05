# #29042 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47495801094
head 6bc065f29c merged into main ceaf7b3e93 as ccb8d92988; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 1 in 950s, failed targets 1; run 1: 99% tests passed, 45 tests failed out of 7711; run 2: Reusable HTTP client body, framing, range, cache, reopen, isolation and cancellation tests passed
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_shader_bindless agc_shader_descriptor_phis agc_shader_empty_table_resolution agc_shader_entry_lane_proof_budget agc_shader_frontend_pair agc_shader_frontend_pair_off agc_shader_image_limits_mixed agc_shader_image_limits_refusals agc_shader_image_limits_table agc_shader_layer_specialization_kept agc_shader_layer_specialization_release agc_shader_layout_pair agc_shader_layout_pair_off agc_shader_memory agc_shader_memory_coherent_atomic_loads agc_shader_nested_parent_scan_budget agc_shader_nested_sampler_snapshot_retry agc_shader_nested_snapshot_retry agc_shader_quad_mask_no_demote agc_shader_region_merge agc_shader_registered_view_churn agc_shader_result_memo_budget agc_shader_result_memo_budget_masked agc_shader_result_memo_budget_threads agc_shader_result_memo_ways agc_shader_result_memo_ways_masked agc_shader_sampler_limits agc_shader_selected_records_direct_image_limit agc_shader_selected_records_direct_pair_limit agc_shader_selected_records_image_limit agc_shader_selected_records_pair_limit agc_shader_shared_table_resolution agc_shader_spanned_shuffle_memory agc_shader_specialized_bda_abi_none agc_shader_specialized_module_kept agc_shader_specialized_module_release agc_shader_srt_read_patching agc_shader_table_binding_growth agc_shader_table_keep agc_shader_table_resolution_growth agc_shader_table_snapshot_reuse agc_shader_table_snapshot_reuse_unmasked agc_shader_type_zero_image_materialization
failed in one of the two runs only (not counted): avplayer_http_patched_modules guest_sandbox_certificate_race

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/Vulkan-Headers/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/RdnaDecoder/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/ControlFlow/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/IntermediateRepresentation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Translation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Optimization/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/SpirvBackend/include -ID:/a/AnyPS5/AnyPS5/3rdparty/SPIRV-Headers/include -ID:/a/AnyPS5/AnyPS5/3rdparty/glslang -O3 -DNDEBUG -std=c++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj -MF core\libs\prx\libSceAgcDriver\CMakeFiles\agc_shader_memory_tests.dir\tests\ShaderMemory.cpp.obj.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp: In function 'void {anonymous}::verifyBindlessHeapLowering()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp:7228:86: error: no match for 'operator[]' (operand types are 'const ShaderRecompiler::BindlessImageAbi::TableUses' and 'int')
 7228 |     require(!reg.uses.empty() && ResourceMaterializer::FindBindlessInterface(reg.uses[0].interfaceId) != nullptr, "bindless heap lowering: bindless table use interfaceId is missing or unregistered");
      |                                                                                      ^
[6534/13131] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_spirv_dump_tests.dir/tests/SpirvDump.cpp.obj
[6535/13131] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_spirv_failure_text_tests.dir/tests/SpirvFailureText.cpp.obj
[6536/13131] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_spirv_branch_targets_tests.dir/tests/SpirvBranchTargets.cpp.obj
```

## failure output
```
4103/7711 Test #4114: agc_shader_bindless .......................................................................................................***Not Run   0.00 sec
          Start 4115: agc_shader_table_binding_growth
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
4104/7711 Test #4115: agc_shader_table_binding_growth ...........................................................................................***Not Run   0.00 sec
          Start 4116: agc_shader_table_resolution_growth
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Release/agc_shader_memory_tests.exe
--
   1/7711 Test #4114: agc_shader_bindless .......................................................................................................***Not Run   0.00 sec
          Start 4115: agc_shader_table_binding_growth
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
4117/7711 Test #4128: agc_shader_descriptor_phis ................................................................................................***Not Run   0.00 sec
          Start 4129: agc_shader_registered_view_churn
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
4118/7711 Test #4129: agc_shader_registered_view_churn ..........................................................................................***Not Run   0.00 sec
          Start 4130: agc_shader_nested_snapshot_retry
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/agc_shader_memory_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/Release/agc_shader_memory_tests.exe
--
  15/7711 Test #4128: agc_shader_descriptor_phis ................................................................................................***Not Run   0.00 sec
          Start 4129: agc_shader_registered_view_churn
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
4106/7711 Test #4117: agc_shader_empty_table_resolution .........................................................................................***Not Run   0.00 sec
          Start 4118: agc_shader_shared_table_resolution
Co
```
