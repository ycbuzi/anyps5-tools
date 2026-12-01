# #27937 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46680371785
head 341cf83594 merged into main 4a7fd1c405 as a842ab8899; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 3278s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7501; run 2: 99% tests passed, 3 tests failed out of 7501
failing on main too: none
new failures: guest_memory ngs2_core_render
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4040/7501 Test #3939: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   19.06 sec
          Start 4056: agc_split_table_call_full
4041/7501 Test #4055: agc_split_table_call ......................................................................................................   Passed    0.08 sec
          Start 4057: agc_split_table_call_none
4042/7501 Test #4056: agc_split_table_call_full .................................................................................................   Passed    0.08 sec
          Start 4058: agc_stack_walk
4043/7501 Test #4058: agc_stack_walk ............................................................................................................   Passed    0.03 sec
          Start 4059: agc_subgroup_barrier
4044/7501 Test #4057: agc_split_table_call_none .................................................................................................   Passed    0.07 sec
          Start 4060: agc_subgroup_clock
4045/7501 Test #4060: agc_subgroup_clock ........................................................................................................   Passed    0.02 sec
          Start 4061: agc_tessellation_factor_ring
4046/7501 Test #4059: agc_subgroup_barrier ......................................................................................................   Passed    0.04 sec
          Start 4062: agc_tessellation_lowering
4047/7501 Test #4061: agc_tessellation_factor_ring ..............................................................................................   Passed    0.03 sec
          Start 4063: agc_tessellation_pipeline_cache
4048/7501 Test #4063: agc_tessellation_pipeline_cache ...........................................................................................   Passed    0.02 sec
          Start 4064: agc_thread_priority
4049/7501 Test #4064: agc_thread_priority .......................................................................................................   Passed    0.03 sec
          Start 4065: agc_trace_file_append
4050/7501 Test #4065: agc_trace_file_append .....................................................................................................   Passed    0.50 sec
          Start 4066: agc_unit_flags_allocation_failure_empty
4051/7501 Test #4066: agc_unit_flags_allocation_failure_empty ...................................................................................   Passed    0.02 sec
          Start 4067: agc_unit_flags_allocation_failure_populated
4052/7501 Test #4067: agc_unit_flags_allocation_failure_populated ...............................................................................   Passed    0.01 sec
          Start 4068: agc_validate_program
--
  20/7501 Test #3939: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.03 sec

          Start  379: pr_overlap_merge_bases
  21/7501 Test  #221: conventions_debt_fragments ................................................................................................   Passed   22.72 sec
          Start 4321: guest_avplayer
  22/7501 Test  #367: pr_overlap_exports ........................................................................................................   Passed   18.96 sec
          Start 4363: guest_ces_mbc_module
  23/7501 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   14.59 sec
          Start 4362: guest_ces_mbc
  24/7501 Test  #360: agc_test_split ............................................................................................................   Passed   16.01 sec
          Start  382: pr_overlap_names
  25/7501 Test #4321: guest_avplayer ............................................................................................................   Passed   15.84 sec
          Start   49: import_audit
6875/7501 Test #6908: guest_memory ..............................................................................................................Exit code 0xc0000409***Exception:   0.43 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 526 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
resident direct mapping bookkeeping: 13.40 MiB per GiB mapped
private usage after unmapping and releasing: +1.28 MiB
[memory] configured flexible memory: 0x1c000000 bytes (448 MiB)
[memory] flexible memory exhausted: request 0x1bf68000 with 0xf0000 of 0x1c000000 in use
Guest memory check failed at core/libs/tests/GuestMemory.cpp:1136
FATAL: abort() (SIGABRT) on thread 118948
    #0 0x00007ffb0e741f18 libc.prx+0x41f18
    #1 0x00007ffb0e9305c1 libc.prx+0x2305c1
    #2 0x00000000011ff9d0
  stack return address candidates:
    [rsp+0x8] 0x00007ffb0e742125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb0e742110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffb3cb019a9 ucrtbase.dll+0xc19a9
    [rsp+0x50] 0x00007ffb3ca52ac0 ucrtbase.dll+0x12ac0
    [rsp+0xb8] 0x00007ffb3cae4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff6598f23e8 guest_memory_tests.exe+0x23e8
    [rsp+0x128] 0x00007ff6599226bf guest_memory_tests.exe+0x326bf
    [rsp+0x338] 0x00007ff6598f176b guest_memory_tests.exe+0x176b
    [rsp+0x348] 0x00007ff659915ea8 guest_memory_tests.exe+0x25ea8
    [rsp+0x378] 0x00007ff6598f13ba guest_memory_tests.exe+0x13ba
    [rsp+0x418] 0x00007ff6598f1080 guest_memory_tests.exe+0x1080
    [rsp+0x458] 0x00007ffb3ed7dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x488] 0x00007ffb3f97f2bc ntdll.dll+0x3f2bc
--
   3/7501 Test #6908: gues
```
