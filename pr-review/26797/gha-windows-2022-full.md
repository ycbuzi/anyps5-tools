# #26797 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47431875697
head f1bb5f8409 merged into main c1580d03da as cb8d85e764; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 861s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7657; run 2: 99% tests passed, 4 tests failed out of 7657
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_shader_memory agc_shader_memory_coherent_atomic_loads

## failure output
```
4097/7657 Test #4106: agc_shader_memory .........................................................................................................***Failed    0.27 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 4109: agc_shader_layer_specialization_release
4098/7657 Test #4108: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.22 sec
          Start 4110: agc_shader_layer_specialization_kept
4099/7657 Test #4109: agc_shader_layer_specialization_release ...................................................................................   Passed    0.12 sec
          Start 4111: agc_shader_specialized_module_release
4100/7657 Test #4107: agc_shader_memory_coherent_atomic_loads ...................................................................................***Failed    0.36 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 4112: agc_shader_specialized_module_kept
4101/7657 Test #4111: agc_shader_specialized_module_release .....................................................................................   Passed    0.12 sec
          Start 4113: agc_shader_mode_register
4102/7657 Test #4112: agc_shader_specialized_module_kept ........................................................................................   Passed    0.12 sec
          Start 4115: agc_shader_replay_tool
4103/7657 Test #4110: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.23 sec
          Start 4116: agc_shared_write
4104/7657 Test #4116: agc_shared_write ..........................................................................................................   Passed    0.31 sec
          Start 4117: agc_shared_write_partial_collect
4105/7657 Test #4117: agc_shared_write_partial_collect ..........................................................................................   Passed    0.14 sec
          Start 4118: agc_shared_write_partial_collect_two_pass
4106/7657 Test #4115: agc_shader_replay_tool ....................................................................................................   Passed    0.55 sec
          Start 4119: agc_snapshot_copy_failure
4107/7657 Test #4119: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 4120: agc_spirv_branch_targets
--
   2/7657 Test #4106: agc_shader_memory .........................................................................................................***Failed    0.26 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 2979: agc_graphics_profile_draw
   3/7657 Test #6526: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 125484
    #0 0x00007fffd3082ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffd3082dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffff20f402b KERNELBASE.dll+0x5402b
4100/7657 Test #4107: agc_shader_memory_coherent_atomic_loads ...................................................................................***Failed    0.36 sec
descriptor web state cap: a web of 1024 per-lane descriptor states over 32 descriptors was not refused

          Start 4112: agc_shader_specialized_module_kept
4101/7657 Test #4111: agc_shader_specialized_module_release .....................................................................................   Passed    0.12 sec
          Start 4113: agc_shader_mode_register
4102/7657 Test #4112: agc_shader_specialized_module_kept ........................................................................................   Passed    0.12 sec
          Start 4115: agc_shader_replay_tool
4103/7657 Test #4110: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.23 sec
          Start 4116: agc_shared_write
4104/7657 Test #4116: agc_shared_write ..........................................................................................................   Passed    0.31 sec
          Start 4117: agc_shared_write_partial_collect
4105/7657 Test #4117: agc_shared_write_partial_collect ..........................................................................................   Passed    0.14 sec
          Start 4118: agc_shared_write_partial_collect_two_pass
4106/7657 Test #4115: agc_shader_replay_tool ....................................................................................................   Passed    0.55 sec
          Start 4119: agc_snapshot_copy_failure
4107/7657 Test #4119: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 4120: agc_spirv_branch_targets
4108/7657 Test #4118: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.23 sec
          Start 4124: agc_spirv_failure_text
4109/7657 Te
```
