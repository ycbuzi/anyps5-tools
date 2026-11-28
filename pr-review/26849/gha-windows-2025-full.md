# #26849 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45517695820
head e7717d4318 merged into main fc54d18d8d as 487ba568b0; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 930s, failed targets 0; run 1: 99% tests passed, 66 tests failed out of 6957; run 2: 99% tests passed, 66 tests failed out of 6957
failing on main too: guest_icu_utf_conversions
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9

## failure output
```
4396/6957 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 523 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4412: guest_job_manager_worker_spin_scale_0.1
4397/6957 Test #4410: guest_job_manager_shutdown_cross_wait .....................................................................................   Passed    0.27 sec
          Start 4413: guest_job_manager_worker_spin_scale_10
4398/6957 Test #4411: guest_job_manager_concurrent_wait .........................................................................................   Passed    0.61 sec
          Start 4414: jpeg_external_toolchain
4399/6957 Test #4404: guest_job_manager_worker_spin .............................................................................................   Passed    4.39 sec
          Start 4415: decoder_jpeg
4400/6957 Test #4415: decoder_jpeg ..............................................................................................................   Passed    0.02 sec
          Start 4416: guest_jpeg_dec_delete
4401/6957 Test #4416: guest_jpeg_dec_delete .....................................................................................................   Passed    0.02 sec
          Start 4417: guest_jpeg_dec_delete_stream
4402/6957 Test #4417: guest_jpeg_dec_delete_stream ..............................................................................................   Passed    0.02 sec
          Start 4418: guest_jpeg_dec_delete_nid
4403/6957 Test #4418: guest_jpeg_dec_delete_nid .................................................................................................   Passed    0.01 sec
          Start 4419: guest_jpeg_dec_delete_stream_nid
4404/6957 Test #4419: guest_jpeg_dec_delete_stream_nid ..........................................................................................   Passed    0.02 sec
          Start 4420: guest_jpeg_input_extent
4405/6957 Test #4420: guest_jpeg_input_extent ...................................................................................................   Passed    0.06 sec
          Start 4421: guest_jpeg_dec
4406/6957 Test #4421: guest_jpeg_dec ............................................................................................................   Passed    0.03 sec
          Start 4422: guest_jpeg_dec_input_control
4407/6957 Test #4422: guest_jpeg_dec_input_control ..............................................................................................   Passed    0.08 sec
--
  68/6957 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 531 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start  223: test_registration
  69/6957 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   24.14 sec
          Start 2728: agc_graphics_profile_draw
  70/6957 Test  #223: test_registration .........................................................................................................   Passed   25.92 sec
          Start  233: rebase_verify
  71/6957 Test #2728: agc_graphics_profile_draw .................................................................................................   Passed   27.57 sec
          Start 2739: agc_driver_graphics
  72/6957 Test #3981: guest_ces_wide ............................................................................................................   Passed   57.29 sec
          Start  234: rebase_verify_shard_1
   1/6957 Test  #948: public_headers ............................................................................................................***Failed    7.29 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 431, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 420, in main
    umbrellas, headers, count = audit()
                                ~~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 341, in audit
    raise RuntimeError("\n".join(errors))
RuntimeError: uset_contains_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\libSceIcu\Set.hpp:31, core\libs\prx\libSceIcu\Set.hpp:37

          Start 3022: agc_driver_pm4_replay
          Start 3670: agc_shader_replay_requests
          Start    1: shader_cache_file_read
          Start    2: request_serializer
   2/6957 Test #3670: agc_shader_replay_requests ................................................................................................   Passed    0.02 sec
          Start    3: shader_ir_use_rewrite
   3/6957 Test    #1: shader_cache_file_read ....................................................................................................   Passed    0.03 sec
          Start    4: shader_ssa_pass_reads
   4/6957 Test    #2: request_serializer ................................................................................................
```
