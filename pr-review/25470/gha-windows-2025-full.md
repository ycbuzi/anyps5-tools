# #25470 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48303779119
head 12ae96c8ff merged into main 1e0df5eb2a as 3c78a39748; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 993s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8376; run 2: 99% tests passed, 2 tests failed out of 8376
failing on main too: guest_software_version_missing
new failures: agc_pipeline_cache_mapped_stress
failed in one of the two runs only (not counted): guest_fios2

## failure output
```
4750/8376 Test #4589: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start 4768: agc_write_tracking
4751/8376 Test #4766: agc_worker_sampler_unselected .............................................................................................   Passed    0.22 sec
          Start 4769: agc_write_tracking_generation_wrap
4752/8376 Test #4767: agc_worker_sampler_process ................................................................................................   Passed    0.22 sec
          Start 4770: agc_write_tracking_mark_order
4753/8376 Test #4769: agc_write_tracking_generation_wrap ........................................................................................   Passed    0.04 sec
          Start 4771: agc_write_tracking_metadata_commit
4754/8376 Test #4770: agc_write_tracking_mark_order .............................................................................................   Passed    0.03 sec
          Start 4772: agc_write_tracking_cpu_write_pin
4755/8376 Test #4771: agc_write_tracking_metadata_commit ........................................................................................   Passed    0.04 sec
          Start 4773: agc_resident_direct_remap
4756/8376 Test #4772: agc_write_tracking_cpu_write_pin ..........................................................................................   Passed    0.05 sec
          Start 4774: agc_rewatched_direct_shared
4757/8376 Test #4773: agc_resident_direct_remap .................................................................................................   Passed    0.03 sec
          Start 4775: agc_import_alias_shared
4758/8376 Test #4774: agc_rewatched_direct_shared ...............................................................................................   Passed    0.03 sec
          Start 4776: agc_compared_shared_generations
4759/8376 Test #4775: agc_import_alias_shared ...................................................................................................   Passed    0.03 sec
          Start 4777: agc_write_tracking_rewatch_import_pages
4760/8376 Test #4776: agc_compared_shared_generations ...........................................................................................   Passed    0.03 sec
          Start 4778: agc_write_tracking_fresh_view
4761/8376 Test #4777: agc_write_tracking_rewatch_import_pages ...................................................................................   Passed    0.04 sec
          Start 4779: agc_write_tracking_own_store_images
4762/8376 Test #4778: agc_write_tracking_fresh_view .............................................................................................   Passed    0.03 sec
--
   4/8376 Test #4589: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  26.25 sec

          Start 7786: guest_file_vector_large_limits
   5/8376 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   26.22 sec
          Start  957: frame_replay_compare
   6/8376 Test #7785: guest_file_vector_large_writes ............................................................................................   Passed   28.81 sec
          Start  193: conventions_function_bodies_shard_3
   7/8376 Test   #43: progress_prs ..............................................................................................................   Passed   30.01 sec
          Start  203: performance_bisect
   8/8376 Test #7786: guest_file_vector_large_limits ............................................................................................   Passed   13.11 sec
          Start  972: test_executable_manifests
   9/8376 Test  #957: frame_replay_compare ......................................................................................................   Passed   21.77 sec
          Start  234: conventions_debt_fragments
5144/8376 Test #5149: guest_fios2 ...............................................................................................................   Passed    0.38 sec
          Start 5165: guest_font_scissor
5145/8376 Test #5164: font_render_surface .......................................................................................................   Passed    0.05 sec
          Start 5166: guest_font_output_pointers
5146/8376 Test #5165: guest_font_scissor ........................................................................................................   Passed    0.04 sec
          Start 5167: guest_font_output_pointers_watched
5147/8376 Test #5163: guest_font ................................................................................................................   Passed    0.10 sec
          Start 5168: guest_font_renderer_lifecycle
5148/8376 Test #5166: guest_font_output_pointers ................................................................................................   Passed    0.04 sec
          Start 5169: guest_font_writing_metrics
5149/8376 Test #5167: guest_font_output_pointers_watched ........................................................................................   Passed    0.04 sec
          Start 5170: guest_font_vertical_layout
5150/8376 Test #5168: guest_font_renderer_lifecycle .............................................................................................   Passed    0.04 sec
          Start 5171: guest_system_font
5151/8376 Test #5169: guest_font_writing_metrics ................................................................................................   Passed    0.04 sec
          Start 5172: guest_font_metrics
5152/8376 Test #5170: guest_font_vertical_layout ................................................................................................   Passed    0.04 sec
          Start 5
```
