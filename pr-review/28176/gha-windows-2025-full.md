# #28176 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46216579603
head 8958f59204 merged into main d71093d47d as 5fbca70208; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2282s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7427; run 2: 99% tests passed, 2 tests failed out of 7427
failing on main too: none
new failures: agc_driver_key_miss
failed in one of the two runs only (not counted): nkwebkit_asyncfilestream

## failure output
```
3068/7427 Test #3070: agc_driver_key_miss .......................................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 540 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
equal keys were not comparable

          Start 3075: agc_driver_last_fragment_outputs_off
3069/7427 Test #3074: agc_driver_label_ordered_flush_unimported .................................................................................***Skipped   0.01 sec
          Start 3076: agc_driver_volume_mip_targets
3070/7427 Test #3075: agc_driver_last_fragment_outputs_off ......................................................................................***Skipped   0.01 sec
          Start 3077: agc_driver_layered_volume_mesh
3071/7427 Test #3076: agc_driver_volume_mip_targets .............................................................................................***Skipped   0.01 sec
          Start 3078: agc_driver_layered_volume_vertex
3072/7427 Test #3077: agc_driver_layered_volume_mesh ............................................................................................***Skipped   0.01 sec
          Start 3079: agc_driver_layered_volume_vertex_no_gpl
3073/7427 Test #3078: agc_driver_layered_volume_vertex ..........................................................................................***Skipped   0.01 sec
          Start 3080: agc_driver_volume_direct_readback
3074/7427 Test #3079: agc_driver_layered_volume_vertex_no_gpl ...................................................................................***Skipped   0.01 sec
          Start 3081: agc_driver_lazy_resolved_abi_switch_set
3075/7427 Test #3080: agc_driver_volume_direct_readback .........................................................................................***Skipped   0.01 sec
          Start 3082: agc_driver_lds_lock_budget
3076/7427 Test #3081: agc_driver_lazy_resolved_abi_switch_set ...................................................................................***Skipped   0.01 sec
          Start 3083: agc_driver_library_keys_narrow_whole_pipelines
3077/7427 Test #3082: agc_driver_lds_lock_budget ................................................................................................***Skipped   0.01 sec
          Start 3084: agc_driver_library_keys_narrow_static_depth_bias_enable
3078/7427 Test #3083: agc_driver_library_keys_narrow_whole_pipelines ............................................................................***Skipped   0.01 sec
          Start 3085: agc_driver_linear_readback_label_off
--
   1/7427 Test #3070: agc_driver_key_miss .......................................................................................................***Failed    0.05 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 547 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
equal keys were not comparable

          Start 4301: guest_ces_wide_module
   2/7427 Test #3981: agc_shader_replay_requests ................................................................................................   Passed    0.04 sec
          Start 4297: guest_ces_unicode_module
   3/7427 Test #3252: agc_driver_pm4_replay .....................................................................................................   Passed    0.43 sec
          Start 4296: guest_ces_unicode
   4/7427 Test #4297: guest_ces_unicode_module ..................................................................................................   Passed   68.88 sec
          Start 6863: guest_file_vector
   5/7427 Test #4296: guest_ces_unicode .........................................................................................................   Passed   69.05 sec
5386/7427 Test #5404: nkwebkit_asyncfilestream ..................................................................................................   Passed    0.06 sec
          Start 5406: nkwebkit_base
5387/7427 Test #5405: nkwebkit_authenticationchallenge ..........................................................................................   Passed    0.05 sec
          Start 5407: nkwebkit_basicfilteroperations
5388/7427 Test #5407: nkwebkit_basicfilteroperations ............................................................................................   Passed    0.05 sec
          Start 5408: nkwebkit_bidicontext
5389/7427 Test #5406: nkwebkit_base .............................................................................................................   Passed    0.09 sec
          Start 5409: nkwebkit_blobdatafilereference
5390/7427 Test #5408: nkwebkit_bidicontext ......................................................................................................   Passed    0.05 sec
          Start 5410: nkwebkit_blobdataitem
5391/7427 Test #5409: nkwebkit_blobdatafilereference ............................................................................................   Passed    0.05 sec
          Start 5411: nkwebkit_bmallocfreelist
5392/7427 Test #5410: nkwebkit_blobdataitem .....................................................................................................   Passed    0.05 sec
          Start 5412: nkwebkit_bmallocisoheap
5393/7427 Test #5411: nkwebkit_bmallocfreelis
```
