# #26100 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48218388229
head 775d59f766 merged into main 42a7962984 as 63b7b22b39; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 1 in 2763s, failed targets 1; run 1: 99% tests passed, 2 tests failed out of 8363; run 2: 99% tests passed, 1 tests failed out of 8363
failing on main too: guest_software_version_missing
new failures: agc_shader_mode_register

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/RdnaDecoder/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/ControlFlow/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/IntermediateRepresentation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Translation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Optimization/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/SpirvBackend/include -ID:/a/AnyPS5/AnyPS5/3rdparty/SPIRV-Headers/include -ID:/a/AnyPS5/AnyPS5/3rdparty/glslang -O3 -DNDEBUG -std=c++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -MF core\libs\prx\libSceAgcDriver\CMakeFiles\agc_shader_mode_register_tests.dir\tests\ShaderModeRegisters.cpp.obj.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp:618:6: error: too many initializers for 'std::__array_traits<main()::Check, 25>::_Type' {aka 'main()::Check [25]'}
  618 |     }};
      |      ^
[5935/12812] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_replay_requests_tests.dir/tests/ShaderReplayRequests.cpp.obj
[5936/12812] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_snapshot_copy_failure_tests.dir/tests/AllocationFailure.cpp.obj
[5937/12812] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shared_write_tests.dir/tests/SharedWrites.cpp.obj
```

## failure output
```
4701/8363 Test #4713: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 4715: agc_shader_replay_tool
4702/8363 Test #4715: agc_shader_replay_tool ....................................................................................................   Passed    0.47 sec
          Start 4716: agc_shared_write
4703/8363 Test #4716: agc_shared_write ..........................................................................................................   Passed    0.07 sec
          Start 4717: agc_shared_write_partial_collect
4704/8363 Test #4717: agc_shared_write_partial_collect ..........................................................................................   Passed    0.04 sec
          Start 4718: agc_shared_write_partial_collect_two_pass
4705/8363 Test #4718: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.04 sec
          Start 4719: agc_snapshot_copy_failure
4706/8363 Test #4719: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4720: agc_spirv_branch_targets
4707/8363 Test #4720: agc_spirv_branch_targets ..................................................................................................   Passed    0.02 sec
          Start 4724: agc_spirv_failure_text
4708/8363 Test #4707: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    0.82 sec
          Start 4725: agc_spirv_lds_atomic_lock
4709/8363 Test #4706: agc_shader_memory .........................................................................................................   Passed    0.84 sec
          Start 4726: agc_spirv_module
4710/8363 Test #4724: agc_spirv_failure_text ....................................................................................................   Passed    0.03 sec
          Start 4727: agc_spirv_narrow_constant_store
4711/8363 Test #4645: agc_shader_disk_cache .....................................................................................................   Passed    5.78 sec
          Start 4728: agc_spirv_narrow_constant_store_full
4712/8363 Test #4725: agc_spirv_lds_atomic_lock .................................................................................................   Passed    0.03 sec
          Start 4729: agc_spirv_narrow_constant_store_none
4713/8363 Test #4726: agc_spirv_module ..........................................................................................................   Passed    0.05 sec
          Start 4730: agc_spirv_subvector_loop_begin
--
   1/8363 Test #4713: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 7684: guest_software_version_missing
          Start 3822: agc_driver_pm4_replay
          Start 4714: agc_shader_replay_requests
          Start 7776: guest_file_vector
   2/8363 Test #4714: agc_shader_replay_requests ................................................................................................   Passed    0.02 sec
          Start   43: progress_prs
   3/8363 Test #7684: guest_software_version_missing ............................................................................................   Passed    0.04 sec
          Start  948: frame_replay_compare
   4/8363 Test #3822: agc_driver_pm4_replay .....................................................................................................   Passed    0.27 sec
          Start   30: pr_overlap_tools
   5/8363 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   13.75 sec
          Start  253: rebase_verify_shard_2
7650/8363 Test #7684: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.10 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 521 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 10608
    #0 0x00007ff9fd524328 libc.prx+0x44328
    #1 0x00007ff9fd74a639 libc.prx+0x26a639
    #2 0x00000000009ff520
  stack return address candidates:
    [rsp+0x8] 0x00007ff9fd5245b2 libc.prx+0x445b2
    [rsp+0x18] 0x00007ffa24e332d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007ffa24e719a9 ucrtbase.dll+0xc19a9
    [rsp+0xc8] 0x00007ffa24e54ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff6c6dc3495 guest_software_version_tests.exe+0x3495
    [rsp+0x1b8] 0x00007ffa27555d26 ntdll.dll+0x15d26
    [rsp+0x278] 0x00007ffa24dc43a1 ucrtbase.dll+0x143a1
    [rsp+0x378] 0x00007ff6c6dc176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff6c6dc1948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x00007ff6c6dc13ba guest_software_version_tests.exe+0x13ba
    [rsp+0x458] 0x00007ff6c6dc1080 guest_software_version_tests.exe+0x1080
    [rsp+0x498] 0x00007ffa252edd37 KERNEL32.DLL+0x2dd37
    [rsp+0x4c8] 0x00007ffa2757f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 10604 '': rip 0x00007ffa276a5f04 ntdll.dll+0x165f04 rsp 0x0000000000f0f9c8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa275c4945 ntdll.dll+0x84945
      0x00007ffa252edd37 KERNEL32.DLL+0x2dd37
--
   3/8363 Test #7684: guest_software_version_missing .................................................
```
