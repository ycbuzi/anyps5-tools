# #29597 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47848930759
head e1f0f56dd8 merged into main 31a0bcaeac as 88379f5add; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3044s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8139; run 2: 99% tests passed, 1 tests failed out of 8139
failing on main too: none
new failures: agc_pipeline_cache_mapped_stress

## failure output
```
4713/8139 Test #4443: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start 4730: guest_appcontent_download_18014398509481984
4714/8139 Test #4729: guest_appcontent_download_18014398509481983 ...............................................................................   Passed    0.04 sec
          Start 4731: guest_appcontent_download_18446744073709551615
4715/8139 Test #4730: guest_appcontent_download_18014398509481984 ...............................................................................   Passed    0.04 sec
          Start 4732: guest_appcontent
4716/8139 Test #4731: guest_appcontent_download_18446744073709551615 ............................................................................   Passed    0.04 sec
          Start 4733: guest_appcontent_license
4717/8139 Test #4732: guest_appcontent ..........................................................................................................   Passed    0.05 sec
          Start 4734: guest_appcontent_entitlements
4718/8139 Test #4733: guest_appcontent_license ..................................................................................................   Passed    0.04 sec
          Start 4735: guest_appcontent_alias_collision
4719/8139 Test #4735: guest_appcontent_alias_collision ..........................................................................................   Passed    0.04 sec
          Start 4736: guest_app_inst_util
4720/8139 Test #4734: guest_appcontent_entitlements .............................................................................................   Passed    0.05 sec
          Start 4737: guest_at9_enc
4721/8139 Test #4737: guest_at9_enc .............................................................................................................   Passed    0.02 sec
          Start 4738: guest_audio3d_report_guest
4722/8139 Test #4738: guest_audio3d_report_guest ................................................................................................   Passed    0.04 sec
          Start 4739: guest_audio3d_parameters
4723/8139 Test #4725: guest_ampr_threads ........................................................................................................   Passed    0.44 sec
          Start 4740: guest_audio3d_port
4724/8139 Test #4739: guest_audio3d_parameters ..................................................................................................   Passed    0.05 sec
          Start 4741: guest_audio3d_speaker_array
4725/8139 Test #4741: guest_audio3d_speaker_array ...............................................................................................   Passed    0.04 sec
--
   3/8139 Test #4443: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start  250: rebase_verify_shard_1
   4/8139 Test  #249: rebase_verify .............................................................................................................   Passed   25.46 sec
          Start 7385: guest_pthread_mutex_contention
   5/8139 Test  #251: rebase_verify_shard_2 .....................................................................................................   Passed   28.02 sec
          Start   41: progress_prs
   6/8139 Test #7557: guest_file_vector .........................................................................................................   Passed   42.82 sec
          Start 3319: agc_graphics_profile_draw
   7/8139 Test  #250: rebase_verify_shard_1 .....................................................................................................   Passed   20.79 sec
          Start 3331: agc_driver_graphics
   8/8139 Test   #41: progress_prs ..............................................................................................................   Passed   22.00 sec
          Start  190: conventions_function_bodies_shard_3
```
