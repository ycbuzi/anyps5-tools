# #28576 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48360778954
head 7d35b3b4c4 merged into main f863b89695 as 04680ad3ec; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1225s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8384; run 2: 99% tests passed, 2 tests failed out of 8384
failing on main too: guest_software_version_missing
new failures: prx_thread_local_destructors
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4652/8384 Test #4590: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   19.21 sec
          Start 4666: agc_shader_shared_table_resolution
4653/8384 Test #4662: agc_shader_bindless .......................................................................................................   Passed    0.49 sec
          Start 4667: agc_shader_table_decode_memo_guest_mode
4654/8384 Test #4665: agc_shader_empty_table_resolution .........................................................................................   Passed    0.16 sec
          Start 4668: agc_shader_shared_table_resolution_inputs
4655/8384 Test #4666: agc_shader_shared_table_resolution ........................................................................................   Passed    0.18 sec
          Start 4669: agc_shader_shared_table_resolution_inputs_verified
4656/8384 Test #4667: agc_shader_table_decode_memo_guest_mode ...................................................................................   Passed    0.18 sec
          Start 4670: agc_shader_selected_records_image_limit
4657/8384 Test #4668: agc_shader_shared_table_resolution_inputs .................................................................................   Passed    0.18 sec
          Start 4671: agc_shader_selected_records_pair_limit
4658/8384 Test #4669: agc_shader_shared_table_resolution_inputs_verified ........................................................................   Passed    0.23 sec
          Start 4672: agc_shader_selected_records_direct_image_limit
4659/8384 Test #4671: agc_shader_selected_records_pair_limit ....................................................................................   Passed    0.34 sec
          Start 4673: agc_shader_selected_records_direct_pair_limit
4660/8384 Test #4673: agc_shader_selected_records_direct_pair_limit .............................................................................   Passed    0.42 sec
          Start 4674: agc_shader_sampler_limits
4661/8384 Test #4670: agc_shader_selected_records_image_limit ...................................................................................   Passed    0.79 sec
          Start 4675: agc_shader_image_limits_table
4662/8384 Test #4672: agc_shader_selected_records_direct_image_limit ............................................................................   Passed    0.85 sec
          Start 4676: agc_shader_image_limits_mixed
4663/8384 Test #4674: agc_shader_sampler_limits .................................................................................................   Passed    0.79 sec
          Start 4677: agc_shader_image_limits_refusals
4664/8384 Test #4677: agc_shader_image_limits_refusals ..........................................................................................   Passed    0.19 sec
          Start 4678: agc_shader_srt_read_patching
--
  13/8384 Test #4590: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.04 sec

          Start 5025: guest_avplayer
  14/8384 Test  #972: test_executable_manifests .................................................................................................   Passed   13.14 sec
          Start   36: progress_history
  15/8384 Test  #234: conventions_debt_fragments ................................................................................................   Passed   15.01 sec
          Start 3423: agc_graphics_profile_draw
  16/8384 Test  #957: frame_replay_compare ......................................................................................................   Passed   21.99 sec
          Start 3436: agc_driver_graphics
  17/8384 Test #5025: guest_avplayer ............................................................................................................   Passed   15.92 sec
          Start 7636: guest_raise_exception
  18/8384 Test   #36: progress_history ..........................................................................................................   Passed   10.29 sec
          Start 1453: test_thread_local_destructors_shard_1
7663/8384 Test #7696: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 724
    #0 0x00007ffd0f667be8 libc.prx+0x47be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffd0f667e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffd3578b82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ffd3578bb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ffd3578cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff608873495 guest_software_version_tests.exe+0x3495
    [rsp+0x148] 0x00007ffd379549fe ntdll.dll+0x349fe
    [rsp+0x188] 0x00007ffd3793b57d ntdll.dll+0x1b57d
    [rsp+0x1f8] 0x00007ffd37972550 ntdll.dll+0x52550
    [rsp+0x248] 0x00007ffd3793a8c1 ntdll.dll+0x1a8c1
    [rsp+0x278] 0x00007ffd37972550 ntdll.dll+0x52550
    [rsp+0x378] 0x00007ff60887176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff608871948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x00007ff6088713ba guest_software_version_tests.exe+0x13ba
    [rsp+0x458] 0x00007ff608871080 guest_software_version_tests.exe+0x1080
    [rsp+0x498] 0x00007ffd368b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x4c8] 0x00007ffd3799edcb ntdll.dll+0x7edcb
  all threads:
  thread 5900 '': rip 0x00007ffd379c3ec4 ntd
```
