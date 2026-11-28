# #19852 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45374328769
head ba8868d734 merged into main 0c2fee0b6f as e00496fb3c; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 2842s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 6875; run 2: 99% tests passed, 4 tests failed out of 6875
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_shader_result_memo_ways_masked guest_sleep_wake

## failure output
```
3613/6875 Test #3622: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.25 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3625: agc_shader_entry_lane_proof_budget
3614/6875 Test #3625: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.11 sec
          Start 3626: agc_shader_memory
3615/6875 Test #3623: agc_shader_layout_pair ....................................................................................................   Passed    0.28 sec
          Start 3627: agc_shader_memory_coherent_atomic_loads
3616/6875 Test #3624: agc_shader_layout_pair_off ................................................................................................   Passed    0.17 sec
          Start 3628: agc_shader_specialized_bda_abi_none
3617/6875 Test #3628: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.22 sec
          Start 3629: agc_shader_layer_specialization_release
3618/6875 Test #3629: agc_shader_layer_specialization_release ...................................................................................   Passed    0.11 sec
          Start 3630: agc_shader_mode_register
3619/6875 Test #3626: agc_shader_memory .........................................................................................................   Passed    1.31 sec
3620/6875 Test #3627: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.30 sec
          Start 3632: agc_shader_replay_tool
          Start 3633: agc_shared_write
3621/6875 Test #3633: agc_shared_write ..........................................................................................................   Passed    0.34 sec
          Start 3634: agc_shared_write_partial_collect
3622/6875 Test #3634: agc_shared_write_partial_collect ..........................................................................................   Passed    0.24 sec
          Start 3635: agc_shared_write_partial_collect_two_pass
3623/6875 Test #3635: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.24 sec
          Start 3636: agc_snapshot_copy_failure
3624/6875 Test #3636: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 3637: agc_spirv_branch_targets
--
   1/6875 Test #3622: agc_shader_result_memo_ways_masked ........................................................................................***Failed    0.13 sec
result memo masked ways: the 17th masked donor in one set did not evict the least recently used entry

          Start 3631: agc_shader_replay_requests
   2/6875 Test #5811: video_out_host_fullscreen_window ..........................................................................................Exit code 0xc0000409***Exception:   0.23 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 73344
    #0 0x00007ffd36361dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffd36361fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffd5c21402b KERNELBASE.dll+0x5402b
6127/6875 Test #6141: guest_sleep_wake ..........................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
FATAL: abort() (SIGABRT) on thread 6748
    #0 0x00007ffd36361dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffd36361fe5 libc.prx+0x41fe5
    [rsp+0x18] 0x00007ffd35f84f8c libkernel.prx+0x104f8c
    [rsp+0x28] 0x00007ffd5c21402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffd5c12bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffd59d323dc libwinpthread-1.dll+0x23dc
    [rsp+0xb8] 0x00007ffd5c12cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6e53f37bb guest_sleep_wake_tests.exe+0x37bb
    [rsp+0x108] 0x00007ffd5e9f2550 ntdll.dll+0x52550
    [rsp+0x208] 0x00007ff6e53f176b guest_sleep_wake_tests.exe+0x176b
    [rsp+0x218] 0x00007ff6e53f1ab8 guest_sleep_wake_tests.exe+0x1ab8
    [rsp+0x248] 0x00007ff6e53f13ba guest_sleep_wake_tests.exe+0x13ba
    [rsp+0x2e8] 0x00007ff6e53f1080 guest_sleep_wake_tests.exe+0x1080
    [rsp+0x328] 0x00007ffd5d324f80 KERNEL32.DLL+0x14f80
    [rsp+0x358] 0x00007ffd5ea1edcb ntdll.dll+0x7edcb
  all threads:
  thread 6168 '': rip 0x00007ffd5ea43ec4 ntdll.dll+0xa3ec4 rsp 0x00000000011df8d8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffd5e9ab77f ntdll.dll+0xb77f
      0x00007ffd5d324f80 KERNEL32.DLL+0x14f80
      0x00007ffd5ea1edcb ntdll.dll+0x7edcb
--
   4/6875 Test #6141: guest_sleep_wake .......................................................
```
