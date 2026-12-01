# #17557 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46697286130
head 7ef1382ead merged into main 1891347284 as 68940633c3; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 557s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7500; run 2: 99% tests passed, 4 tests failed out of 7500
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4012/7500 Test #3939: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   19.27 sec
          Start 4024: agc_shader_result_memo_budget_masked
4013/7500 Test #4021: agc_shader_frontend_pair_off ..............................................................................................   Passed    0.13 sec
          Start 4025: agc_shader_result_memo_ways
4014/7500 Test #4023: agc_shader_result_memo_budget_threads .....................................................................................   Passed    0.23 sec
          Start 4026: agc_shader_result_memo_ways_masked
4015/7500 Test #4024: agc_shader_result_memo_budget_masked ......................................................................................   Passed    0.23 sec
          Start 4027: agc_shader_layout_pair
4016/7500 Test #4025: agc_shader_result_memo_ways ...............................................................................................   Passed    0.24 sec
          Start 4028: agc_shader_layout_pair_off
4017/7500 Test #4026: agc_shader_result_memo_ways_masked ........................................................................................   Passed    0.13 sec
          Start 4029: agc_shader_entry_lane_proof_budget
4018/7500 Test #4027: agc_shader_layout_pair ....................................................................................................   Passed    0.16 sec
          Start 4030: agc_shader_memory
4019/7500 Test #4028: agc_shader_layout_pair_off ................................................................................................   Passed    0.16 sec
          Start 4031: agc_shader_memory_coherent_atomic_loads
4020/7500 Test #4029: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.12 sec
          Start 4032: agc_shader_specialized_bda_abi_none
4021/7500 Test #4032: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.13 sec
          Start 4033: agc_shader_layer_specialization_release
4022/7500 Test #4033: agc_shader_layer_specialization_release ...................................................................................   Passed    0.24 sec
          Start 4034: agc_shader_layer_specialization_kept
4023/7500 Test #4034: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.23 sec
          Start 4035: agc_shader_specialized_module_release
4024/7500 Test #4035: agc_shader_specialized_module_release .....................................................................................   Passed    0.23 sec
          Start 4036: agc_shader_specialized_module_kept
--
  22/7500 Test #3939: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.09 sec

          Start  864: title_run
  23/7500 Test #6657: guest_sandbox_certificate_race ............................................................................................   Passed   16.36 sec
          Start  367: pr_overlap_exports
  24/7500 Test  #221: conventions_debt_fragments ................................................................................................   Passed   28.01 sec
          Start  379: pr_overlap_merge_bases
  25/7500 Test  #360: agc_test_split ............................................................................................................   Passed   26.93 sec
          Start 4321: guest_avplayer
  26/7500 Test  #864: title_run .................................................................................................................   Passed   18.97 sec
          Start  382: pr_overlap_names
  27/7500 Test  #367: pr_overlap_exports ........................................................................................................   Passed   15.32 sec
          Start  384: release_package
6692/7500 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.07 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6f37b18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3952
    #0 0x00007ffb701b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb701b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb962f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb968abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb968acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6f37b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb98b92550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6f37b176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6f37b1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6f37b13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6f37b1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb97fc4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb98bbedcb ntdll.dll+0x7edcb
  all threads:
  thread 8032 '': rip 0x00007ffb98be3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000015ff998 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb98b4b77f ntdll.dll+0xb77f
      0x00007ffb97fc4f80 KERNEL32.DLL+0x14f80
      0x00007ffb98b
```
