# #28697 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47009050241
head 987b341998 merged into main ac7ee4bb72 as 881340ae99; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 764s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7499; run 2: 99% tests passed, 2 tests failed out of 7499
failing on main too: none
new failures: guest_icu_comparisons
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4020/7499 Test #3939: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   15.91 sec
          Start 4032: agc_shader_specialized_bda_abi_none
4021/7499 Test #4032: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.03 sec
          Start 4033: agc_shader_layer_specialization_release
4022/7499 Test #4030: agc_shader_memory .........................................................................................................   Passed    0.90 sec
          Start 4034: agc_shader_layer_specialization_kept
4023/7499 Test #4033: agc_shader_layer_specialization_release ...................................................................................   Passed    0.03 sec
          Start 4035: agc_shader_specialized_module_release
4024/7499 Test #4031: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    0.90 sec
          Start 4036: agc_shader_specialized_module_kept
4025/7499 Test #4034: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.02 sec
          Start 4037: agc_shader_mode_register
4026/7499 Test #4035: agc_shader_specialized_module_release .....................................................................................   Passed    0.03 sec
          Start 4039: agc_shader_replay_tool
4027/7499 Test #4036: agc_shader_specialized_module_kept ........................................................................................   Passed    0.03 sec
          Start 4040: agc_shared_write
4028/7499 Test #4040: agc_shared_write ..........................................................................................................   Passed    0.15 sec
          Start 4041: agc_shared_write_partial_collect
4029/7499 Test #4041: agc_shared_write_partial_collect ..........................................................................................   Passed    0.06 sec
          Start 4042: agc_shared_write_partial_collect_two_pass
4030/7499 Test #4042: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.06 sec
          Start 4043: agc_snapshot_copy_failure
4031/7499 Test #4043: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 4044: agc_spirv_branch_targets
4032/7499 Test #4044: agc_spirv_branch_targets ..................................................................................................   Passed    0.04 sec
          Start 4048: agc_spirv_failure_text
--
  42/7499 Test #3939: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.07 sec

          Start  376: pr_overlap_branch_scan_exports
  43/7499 Test  #270: select_tests_SelectArgumentTests ..........................................................................................   Passed   11.61 sec
          Start  488: conventions_blob_reads
  44/7499 Test  #864: title_run .................................................................................................................   Passed   14.29 sec
          Start  182: conventions_function_bodies_shard_5
  45/7499 Test  #380: pr_overlap_export_cache ...................................................................................................   Passed   15.37 sec
          Start 6801: guest_raise_exception
  46/7499 Test  #488: conventions_blob_reads ....................................................................................................   Passed    8.77 sec
          Start  287: configure_seed_check_name_round_trips
  47/7499 Test  #376: pr_overlap_branch_scan_exports ............................................................................................   Passed   13.59 sec
          Start  181: conventions_function_bodies_shard_4
5083/7499 Test #4697: guest_icu_comparisons .....................................................................................................***Timeout  20.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 5103: guest_jxr_wmp_lossy_formats
5084/7499 Test #5102: guest_jxr_wmp_roundtrip ...................................................................................................   Passed    0.40 sec
          Start 5104: guest_jxr_factory
5085/7499 Test #5100: guest_jxr_bitio ...........................................................................................................   Passed    0.46 sec
          Start 5105: guest_jxr_simple_bit_io
5086/7499 Test #5104: guest_jxr_factory .........................................................................................................   Passed    0.04 sec
          Start 5106: guest_jxr_bitioinfo
5087/7499 Test #5105: guest_jxr_simple_bit_io ...................................................................................................   Passed    0.05 sec
          Start 5107: guest_jxr_decode_create
5088/7499 Test #5106: guest_jxr_bitioinfo .......................................................................................................   Passed    0.04 sec
          Start 5108: keyboard_input
5089/7499 Test #5107: guest_jxr_decode_create ...........................................................
```
