# #25483 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47593772401
head 119879308f merged into main d89e8c4fb4 as d6748e383d; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 644s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7943; run 2: 99% tests passed, 3 tests failed out of 7943
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: relinker_game_patch

## failure output
```
7624/7943 Test #7659: relinker_game_patch .......................................................................................................***Failed    0.02 sec
accepted: expected `Instruction truncated after prefixes`

          Start 7660: call_registry_writer
7625/7943 Test #7660: call_registry_writer ......................................................................................................   Passed    0.01 sec
          Start 7661: code_instruction_collector_address_size
7626/7943 Test #7661: code_instruction_collector_address_size ...................................................................................   Passed    0.01 sec
          Start 7662: windows_guest_export_aliases
7627/7943 Test #7662: windows_guest_export_aliases ..............................................................................................   Passed    0.01 sec
          Start 7663: windows_dependency_diagnostics_runtime_dependencies
7628/7943 Test #7663: windows_dependency_diagnostics_runtime_dependencies .......................................................................   Passed    0.01 sec
          Start 7664: windows_dependency_diagnostics_missing_symbol_diamond
7629/7943 Test #7656: mulx_lowering .............................................................................................................   Passed    0.19 sec
          Start 7665: windows_dependency_diagnostics_ordinal_missing
7630/7943 Test #7664: windows_dependency_diagnostics_missing_symbol_diamond .....................................................................   Passed    0.04 sec
          Start 7666: windows_dependency_diagnostics_ordinal_present
7631/7943 Test #7666: windows_dependency_diagnostics_ordinal_present ............................................................................   Passed    0.04 sec
7632/7943 Test #7665: windows_dependency_diagnostics_ordinal_missing ............................................................................   Passed    0.05 sec
          Start 7278: guest_named_shm_windows_reuse
7633/7943 Test #7278: guest_named_shm_windows_reuse .............................................................................................   Passed    0.28 sec
          Start 7279: guest_named_shm_windows_short_temp_reuse
7634/7943 Test #7647: shift_lowering ............................................................................................................   Passed    0.76 sec
          Start 7667: windows_dependency_diagnostics_forwarded_missing
7635/7943 Test #7667: windows_dependency_diagnostics_forwarded_missing ..........................................................................   Passed    0.04 sec
          Start 7668: windows_dependency_diagnostics_forwarded_present
7636/7943 Test #7668: windows_dependency_diagnostics_forwarded_present ..........................................................................   Passed    0.04 sec
--
   1/7943 Test #7659: relinker_game_patch .......................................................................................................***Failed    0.02 sec
accepted: expected `Instruction truncated after prefixes`

          Start 7368: guest_file_vector
   2/7943 Test #4380: agc_shader_replay_requests ................................................................................................   Passed    0.09 sec
          Start 3223: agc_driver_graphics
   3/7943 Test #6809: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 135692
    #0 0x00007ffbd97a2c68 libc.prx+0x42c68
  stack return address candidates:
6791/7943 Test #6810: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 7908
    #0 0x00007ffbd81b2c68 libc.prx+0x42c68
  stack return address candidates:
    [rsp+0x8] 0x00007ffbd81b2e95 libc.prx+0x42e95
    [rsp+0x28] 0x00007ffbfe63402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffbfe9dbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffbfe9dcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6a839182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff6a839de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffc00f7bf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffc00fb2500 ntdll.dll+0x52500
    [rsp+0x3b8] 0x00007ffc00000000 SHELL32.dll+0x2f0000
    [rsp+0x4e8] 0x00007ff6a839176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff6a8392258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff6a83913ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff6a8391080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+
```
