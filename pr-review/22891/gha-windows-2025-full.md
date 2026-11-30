# #22891 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46341618156
head 1b6e324ef3 merged into main 06b3505cf7 as ede23e54a5; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 433s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7467; run 2: 99% tests passed, 2 tests failed out of 7467
failing on main too: none
new failures: nkwebkit_securityorigin
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4175/7467 Test #3920: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   15.98 sec
          Start 4191: guest_at9_enc
4176/7467 Test #4177: guest_ampr_markers ........................................................................................................   Passed    0.41 sec
4177/7467 Test #4191: guest_at9_enc .............................................................................................................   Passed    0.02 sec
          Start 4192: guest_audio3d_report_guest
          Start 4193: guest_audio3d_parameters
4178/7467 Test #4192: guest_audio3d_report_guest ................................................................................................   Passed    0.03 sec
          Start 4194: guest_audio3d_port
4179/7467 Test #4193: guest_audio3d_parameters ..................................................................................................   Passed    0.04 sec
          Start 4195: guest_audio3d_speaker_array
4180/7467 Test #4179: guest_ampr_threads ........................................................................................................   Passed    0.44 sec
          Start 4196: guest_audio3d_mixer
4181/7467 Test #4196: guest_audio3d_mixer .......................................................................................................   Passed    0.01 sec
          Start 4197: audio_in_default_input
4182/7467 Test #4195: guest_audio3d_speaker_array ...............................................................................................   Passed    0.03 sec
          Start 4198: guest_audio_in_errors
4183/7467 Test #4198: guest_audio_in_errors .....................................................................................................   Passed    0.09 sec
          Start 4199: guest_audio_in_capture
4184/7467 Test #4199: guest_audio_in_capture ....................................................................................................   Passed    0.25 sec
          Start 4200: guest_audio_in_no_device
4185/7467 Test #4200: guest_audio_in_no_device ..................................................................................................   Passed    0.13 sec
          Start 4201: guest_audio_in_open_within
4186/7467 Test #4201: guest_audio_in_open_within ................................................................................................   Passed    0.08 sec
          Start 4202: guest_audio_in_open_stall
4187/7467 Test #4197: audio_in_default_input ....................................................................................................   Passed    1.20 sec
          Start 4203: guest_audio_in_ps4_open
--
  20/7467 Test #3920: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.09 sec

          Start 6769: guest_raise_exception
  21/7467 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   11.24 sec
          Start  878: test_executable_manifests
  22/7467 Test  #367: pr_overlap_exports ........................................................................................................   Passed   13.15 sec
          Start  382: pr_overlap_names
  23/7467 Test  #188: conventions_function_bodies_shard_11 ......................................................................................   Passed   12.58 sec
          Start  219: conventions_unknown_nids
  24/7467 Test #6769: guest_raise_exception .....................................................................................................   Passed   12.09 sec
          Start  380: pr_overlap_export_cache
  25/7467 Test  #382: pr_overlap_names ..........................................................................................................   Passed    8.64 sec
          Start  300: vulkan_validation_gate_commands
5652/7467 Test #5666: nkwebkit_securityorigin ...................................................................................................Exit code 0xc0000374***Exception:   0.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 522 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 5672: nkwebkit_serializedcryptokeywrap
5653/7467 Test #5670: nkwebkit_securityoriginfromstring .........................................................................................   Passed    0.04 sec
          Start 5673: nkwebkit_sessioncookieisolation
5654/7467 Test #5671: nkwebkit_securitypolicy ...................................................................................................   Passed    0.03 sec
          Start 5674: nkwebkit_sessioncookies
5655/7467 Test #5672: nkwebkit_serializedcryptokeywrap ..........................................................................................   Passed    0.03 sec
          Start 5675: nkwebkit_settingsbase
5656/7467 Test #5673: nkwebkit_sessioncookieisolation ...........................................................................................   Passed    0.03 sec
          Start 5676: nkwebkit_settingsbasedefaults
5657/7467 Test #5674: nkwebkit_sessioncookies ...................................................................................................   Passed    0.03 sec
          Start 5677: nkwebkit_sha1
5658/7467 Test #5675: nkwebkit_settingsbase .....................................................................................................   Passed    0.03 sec
          Start 5678: nkwe
```
