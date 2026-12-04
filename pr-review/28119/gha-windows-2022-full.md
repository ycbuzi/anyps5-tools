# #28119 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47226226806
head 514e072911 merged into main 5ff6ec4365 as 406fb4a450; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1382s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7573; run 2: 99% tests passed, 5 tests failed out of 7573
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress guest_webrtc_thread

## failure output
```
4052/7573 Test #3974: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   19.57 sec
          Start 4064: agc_shader_entry_lane_proof_budget
4053/7573 Test #4062: agc_shader_layout_pair ....................................................................................................   Passed    0.13 sec
          Start 4065: agc_shader_memory
4054/7573 Test #4063: agc_shader_layout_pair_off ................................................................................................   Passed    0.14 sec
          Start 4066: agc_shader_memory_coherent_atomic_loads
4055/7573 Test #4064: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.11 sec
          Start 4067: agc_shader_specialized_bda_abi_none
4056/7573 Test #4067: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.14 sec
          Start 4068: agc_shader_layer_specialization_release
4057/7573 Test #4068: agc_shader_layer_specialization_release ...................................................................................   Passed    0.12 sec
          Start 4069: agc_shader_layer_specialization_kept
4058/7573 Test #4069: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.11 sec
          Start 4070: agc_shader_specialized_module_release
4059/7573 Test #4070: agc_shader_specialized_module_release .....................................................................................   Passed    0.12 sec
          Start 4071: agc_shader_specialized_module_kept
4060/7573 Test #4071: agc_shader_specialized_module_kept ........................................................................................   Passed    0.26 sec
          Start 4072: agc_shader_mode_register
4061/7573 Test #4065: agc_shader_memory .........................................................................................................   Passed    1.44 sec
          Start 4074: agc_shader_replay_tool
4062/7573 Test #4066: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.46 sec
          Start 4075: agc_shared_write
4063/7573 Test #4075: agc_shared_write ..........................................................................................................   Passed    0.33 sec
          Start 4076: agc_shared_write_partial_collect
4064/7573 Test #4074: agc_shader_replay_tool ....................................................................................................   Passed    0.39 sec
          Start 4077: agc_shared_write_partial_collect_two_pass
--
  22/7573 Test #3974: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.02 sec

          Start 6730: guest_sandbox_certificate_race
  23/7573 Test  #864: title_run .................................................................................................................   Passed   15.30 sec
          Start  367: pr_overlap_exports
  24/7573 Test  #221: conventions_debt_fragments ................................................................................................   Passed   21.34 sec
          Start 4370: guest_avplayer
  25/7573 Test  #360: agc_test_split ............................................................................................................   Passed   24.53 sec
          Start  379: pr_overlap_merge_bases
  26/7573 Test #6730: guest_sandbox_certificate_race ............................................................................................   Passed   16.59 sec
          Start 4411: guest_ces_mbc
  27/7573 Test  #367: pr_overlap_exports ........................................................................................................   Passed   23.45 sec
          Start 4377: avplayer_http_patched_modules
6766/7573 Test #6786: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.35 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff79a4e18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 772
    #0 0x00007ffbe2a42398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ffbe2a425a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ffc12be402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc1306bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc1306cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff79a4e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc15372550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff79a4e176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff79a4e1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff79a4e13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff79a4e1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc139b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc1539edcb ntdll.dll+0x7edcb
  all threads:
  thread 2412 '': rip 0x00007ffc153c3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000145fab8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffc1532b77f ntdll.dll+0xb77f
      0x00007ffc139b4f80 KERNEL32.DLL+0x14f8
```
