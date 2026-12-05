# #29042 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47495801094
head 6bc065f29c merged into main ceaf7b3e93 as 256dcc7092; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 1 in 1060s, failed targets 1; run 1: bindless key tests passed; run 2: bindless key tests passed
failing on main too: none
new failures: agc_driver_bindless_table agc_driver_texture_service agc_driver_texture_service_driver agc_driver_texture_service_one_dimensional_array agc_driver_texture_service_per_use_gain agc_shader_bindless agc_shader_descriptor_phis agc_shader_empty_table_resolution agc_shader_entry_lane_proof_budget agc_shader_frontend_pair agc_shader_frontend_pair_off agc_shader_image_limits_mixed agc_shader_image_limits_refusals agc_shader_image_limits_table agc_shader_layer_specialization_kept agc_shader_layer_specialization_release agc_shader_layout_pair agc_shader_layout_pair_off agc_shader_memory agc_shader_memory_coherent_atomic_loads agc_shader_nested_parent_scan_budget agc_shader_nested_sampler_snapshot_retry agc_shader_nested_snapshot_retry agc_shader_quad_mask_no_demote agc_shader_region_merge agc_shader_registered_view_churn agc_shader_result_memo_budget agc_shader_result_memo_budget_masked agc_shader_result_memo_budget_threads agc_shader_result_memo_ways agc_shader_result_memo_ways_masked agc_shader_sampler_limits agc_shader_selected_records_direct_image_limit agc_shader_selected_records_direct_pair_limit agc_shader_selected_records_image_limit agc_shader_selected_records_pair_limit agc_shader_shared_table_resolution agc_shader_spanned_shuffle_memory agc_shader_specialized_bda_abi_none agc_shader_specialized_module_kept agc_shader_specialized_module_release agc_shader_srt_read_patching agc_shader_table_binding_growth agc_shader_table_keep agc_shader_table_resolution_growth agc_shader_table_snapshot_reuse agc_shader_table_snapshot_reuse_unmasked agc_shader_type_zero_image_materialization
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/Vulkan-Headers/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/RdnaDecoder/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/ControlFlow/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/IntermediateRepresentation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Translation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Optimization/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/SpirvBackend/include -ID:/a/AnyPS5/AnyPS5/3rdparty/SPIRV-Headers/include -ID:/a/AnyPS5/AnyPS5/3rdparty/glslang -O3 -DNDEBUG -std=c++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj -MF core\libs\prx\libSceAgcDriver\CMakeFiles\agc_shader_memory_tests.dir\tests\ShaderMemory.cpp.obj.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/tests/ShaderMemory.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp: In function 'void {anonymous}::verifyBindlessHeapLowering()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderMemory.cpp:7228:86: error: no match for 'operator[]' (operand types are 'const ShaderRecompiler::BindlessImageAbi::TableUses' and 'int')
 7228 |     require(!reg.uses.empty() && ResourceMaterializer::FindBindlessInterface(reg.uses[0].interfaceId) != nullptr, "bindless heap lowering: bindless table use interfaceId is missing or unregistered");
      |                                                                                      ^
[6533/13131] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj
[6534/13131] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_spirv_dump_tests.dir/tests/SpirvDump.cpp.obj
[6535/13131] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_spirv_branch_targets_tests.dir/tests/SpirvBranchTargets.cpp.obj
```

## failure output
```
2751/7711 Test #2751: agc_driver_bindless_table .................................................................................................***Failed    0.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 519 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 2754: agc_driver_buffer_load_store_draw_pipeline
2752/7711 Test #2752: agc_driver_bindless_flag_off ..............................................................................................***Skipped   0.04 sec
          Start 2755: agc_driver_buffer_load_store_plan_verify
2753/7711 Test #2754: agc_driver_buffer_load_store_draw_pipeline ................................................................................***Skipped   0.01 sec
          Start 2756: agc_driver_buffer_raw_record_tail_no_exact
2754/7711 Test #2755: agc_driver_buffer_load_store_plan_verify ..................................................................................***Skipped   0.01 sec
          Start 2757: agc_driver_cmask_fast_clear
2755/7711 Test #2756: agc_driver_buffer_raw_record_tail_no_exact ................................................................................***Skipped   0.01 sec
          Start 2758: agc_driver_coherent_atomic_loads_enabled
2756/7711 Test #2758: agc_driver_coherent_atomic_loads_enabled ..................................................................................***Skipped   0.01 sec
          Start 2759: agc_driver_color_write_mask_dynamic_unsuppressed
2757/7711 Test #2759: agc_driver_color_write_mask_dynamic_unsuppressed ..........................................................................***Skipped   0.00 sec
          Start 2760: agc_driver_color_write_mask_dynamic_in_pipeline
2758/7711 Test #2753: agc_driver_bindless_flag_on ...............................................................................................***Skipped   0.04 sec
          Start 2761: agc_driver_compute_user_data_calls_registered
2759/7711 Test #2760: agc_driver_color_write_mask_dynamic_in_pipeline ...........................................................................***Skipped   0.01 sec
          Start 2765: agc_driver_copied_writer_copy_draw_pipeline
2760/7711 Test #2761: agc_driver_compute_user_data_calls_registered .............................................................................***Skipped   0.01 sec
          Start 2766: agc_driver_copied_writer_copy_plan_verify
--
   1/7711 Test #2751: agc_driver_bindless_table .................................................................................................***Failed    0.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 519 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
bindless key tests passed
heap capacity tests passed
bindless table test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3887: agc_driver_texture_service_one_dimensional_array
   2/7711 Test #3882: agc_driver_texture_service ................................................................................................***Failed    0.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 517 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

3874/7711 Test #3882: agc_driver_texture_service ................................................................................................***Failed    0.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3885: agc_driver_texture_service_flag_on
3875/7711 Test #3883: agc_driver_texture_service_driver .........................................................................................***Failed    0.04 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
texture service test failed: AGC graphics: vkCreateInstance: Vulkan result -9

          Start 3886: agc_driver_texture_service_per_use_gain
3876/7711 Test #3876: agc_driver_wait_producer_chain ......................
```
