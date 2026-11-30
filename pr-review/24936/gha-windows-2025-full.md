# #24936 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46461643027
head 1fd75ef4b1 merged into main 9a1d772cf1 as a15da50575; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 994s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7492; run 2: 99% tests passed, 2 tests failed out of 7492
failing on main too: agc_pipeline_cache_mapped_stress
new failures: prx_thread_local_destructors

## failure output
```
4049/7492 Test #3932: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   17.20 sec
          Start 4065: agc_vertex_barrier
4050/7492 Test #4064: agc_vendor_dump ...........................................................................................................   Passed    0.04 sec
          Start 4066: agc_vertex_input
4051/7492 Test #4065: agc_vertex_barrier ........................................................................................................   Passed    0.03 sec
          Start 4067: agc_vertex_input_validation
4052/7492 Test #4067: agc_vertex_input_validation ...............................................................................................   Passed    0.14 sec
          Start 4068: agc_vertex_layer_export
4053/7492 Test #4068: agc_vertex_layer_export ...................................................................................................   Passed    0.03 sec
          Start 4069: agc_vop1_control_decode
4054/7492 Test #4069: agc_vop1_control_decode ...................................................................................................   Passed    0.02 sec
          Start 4070: agc_vop1_sdwa_move_decode
4055/7492 Test #4070: agc_vop1_sdwa_move_decode .................................................................................................   Passed    0.03 sec
          Start 4071: agc_vop2_encoding_decode
4056/7492 Test #4071: agc_vop2_encoding_decode ..................................................................................................   Passed    0.03 sec
          Start 4072: agc_vop3_interp_decode
4057/7492 Test #4072: agc_vop3_interp_decode ....................................................................................................   Passed    0.03 sec
          Start 4073: agc_wave_control_decode
4058/7492 Test #4073: agc_wave_control_decode ...................................................................................................   Passed    0.04 sec
          Start 4074: agc_worker_affinity
4059/7492 Test #4074: agc_worker_affinity .......................................................................................................***Skipped   0.03 sec
          Start 4075: agc_worker_affinity_explicit
4060/7492 Test #4075: agc_worker_affinity_explicit ..............................................................................................***Skipped   0.02 sec
          Start 4076: agc_worker_sampler_default
4061/7492 Test #4076: agc_worker_sampler_default ................................................................................................   Passed    0.23 sec
          Start 4077: agc_worker_sampler_selected
--
  18/7492 Test #3932: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  28.55 sec

          Start 4314: guest_avplayer
  19/7492 Test   #36: progress_prs ..............................................................................................................   Passed   29.44 sec
          Start  878: test_executable_manifests
  20/7492 Test  #221: conventions_debt_fragments ................................................................................................   Passed   26.59 sec
          Start  864: title_run
  21/7492 Test  #367: pr_overlap_exports ........................................................................................................   Passed   15.32 sec
          Start  379: pr_overlap_merge_bases
  22/7492 Test  #864: title_run .................................................................................................................   Passed   12.09 sec
          Start 6794: guest_raise_exception
  23/7492 Test  #878: test_executable_manifests .................................................................................................   Passed   14.48 sec
          Start  300: vulkan_validation_gate_commands
1188/7492 Test #1156: prx_thread_local_destructors ..............................................................................................***Failed   10.77 sec
CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/ThreadLocalDestructors.cmake:89 (message):
  On Windows a thread_local destructor in a module runs after emulated TLS
  freed the object; keep such objects in HostThreadLocal:

    libSceAddressSanitizer.prx: _ZN4Asan7Runtime19ReportRangesOverlapEPKcyyyyyyy registers a thread_local destructor
    libSceAddressSanitizer.prx: _ZN4Asan7Runtime12_GLOBAL__N_1L13CurrentThreadEv registers a thread_local destructor



          Start 1190: guest_gnm_neo_default_state
1189/7492 Test #1188: guest_gnm_neo_shaders .....................................................................................................   Passed    0.03 sec
          Start 1191: guest_division_prx_abi
1190/7492 Test #1190: guest_gnm_neo_default_state ...............................................................................................   Passed    0.02 sec
          Start 1192: guest_legacy_freetype_new_glyph
1191/7492 Test #1189: guest_agc_driver_unknown ..................................................................................................   Passed    0.04 sec
          Start 1193: guest_legacy_freetype_new_glyph_nid
1192/7492 Test #1191: guest_division_prx_abi ....................................................................................................   Passed    0.03 sec
          Start 1194: guest_freetype_curve_bounds
1193/7492 Test #1192: guest_legacy_freetype_new_glyph ...........................................................................................   Passed    0.04 sec
          Start 1195: guest_webrtc_file_wrapper
1194/7492 Test #1193: guest_legacy_freetype_new_glyph_nid .......................................................................................   Passed    0.05 sec
          Start 1196: gue
```
