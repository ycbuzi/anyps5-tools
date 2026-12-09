# #26100 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48218388229
head 775d59f766 merged into main 42a7962984 as c5eca581e3; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 1 in 4170s, failed targets 1; run 1: 99% tests passed, 3 tests failed out of 8363; run 2: 99% tests passed, 2 tests failed out of 8363
failing on main too: guest_fios2 guest_sandbox_certificate_race guest_software_version_missing
new failures: agc_shader_mode_register

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/RdnaDecoder/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/ControlFlow/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/IntermediateRepresentation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Translation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Optimization/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/SpirvBackend/include -ID:/a/AnyPS5/AnyPS5/3rdparty/SPIRV-Headers/include -ID:/a/AnyPS5/AnyPS5/3rdparty/glslang -O3 -DNDEBUG -std=c++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -MF core\libs\prx\libSceAgcDriver\CMakeFiles\agc_shader_mode_register_tests.dir\tests\ShaderModeRegisters.cpp.obj.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp:618:6: error: too many initializers for 'std::__array_traits<main()::Check, 25>::_Type' {aka 'main()::Check [25]'}
  618 |     }};
      |      ^
[5935/12812] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/Execution/src/ShaderMemory.cpp.obj
[5936/12812] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_snapshot_copy_failure_tests.dir/tests/AllocationFailure.cpp.obj
[5937/12812] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_replay_requests_tests.dir/tests/ShaderReplayRequests.cpp.obj
```

## failure output
```
4701/8363 Test #4713: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 4715: agc_shader_replay_tool
4702/8363 Test #4706: agc_shader_memory .........................................................................................................   Passed    1.91 sec
4703/8363 Test #4707: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    1.85 sec
          Start 4716: agc_shared_write
          Start 4717: agc_shared_write_partial_collect
4704/8363 Test #4717: agc_shared_write_partial_collect ..........................................................................................   Passed    0.33 sec
          Start 4718: agc_shared_write_partial_collect_two_pass
4705/8363 Test #4716: agc_shared_write ..........................................................................................................   Passed    0.42 sec
          Start 4719: agc_snapshot_copy_failure
4706/8363 Test #4719: agc_snapshot_copy_failure .................................................................................................   Passed    0.04 sec
          Start 4720: agc_spirv_branch_targets
4707/8363 Test #4718: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.30 sec
          Start 4724: agc_spirv_failure_text
4708/8363 Test #4720: agc_spirv_branch_targets ..................................................................................................   Passed    0.25 sec
          Start 4725: agc_spirv_lds_atomic_lock
4709/8363 Test #4724: agc_spirv_failure_text ....................................................................................................   Passed    0.28 sec
          Start 4726: agc_spirv_module
4710/8363 Test #4725: agc_spirv_lds_atomic_lock .................................................................................................   Passed    0.25 sec
          Start 4727: agc_spirv_narrow_constant_store
4711/8363 Test #4726: agc_spirv_module ..........................................................................................................   Passed    0.31 sec
          Start 4728: agc_spirv_narrow_constant_store_full
4712/8363 Test #4727: agc_spirv_narrow_constant_store ...........................................................................................   Passed    0.31 sec
          Start 4729: agc_spirv_narrow_constant_store_none
4713/8363 Test #4715: agc_shader_replay_tool ....................................................................................................   Passed    1.60 sec
          Start 4730: agc_spirv_subvector_loop_begin
--
   1/8363 Test #4713: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 5147: guest_fios2
          Start 7684: guest_software_version_missing
          Start 3822: agc_driver_pm4_replay
          Start 4714: agc_shader_replay_requests
   2/8363 Test #7684: guest_software_version_missing ............................................................................................   Passed    0.25 sec
          Start 7776: guest_file_vector
   3/8363 Test #4714: agc_shader_replay_requests ................................................................................................   Passed    0.24 sec
          Start   43: progress_prs
   4/8363 Test #3822: agc_driver_pm4_replay .....................................................................................................   Passed    0.61 sec
          Start  963: test_executable_manifests
   5/8363 Test #5147: guest_fios2 ...............................................................................................................   Passed    0.63 sec
          Start   30: pr_overlap_tools
5133/8363 Test #5147: guest_fios2 ...............................................................................................................Exit code 0xc0000409***Exception:   0.41 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1139 RunThread] RunThread entry=0x7ff909dc9de0 arg=0000000000000000 self=00000002000001e0
guest_fios2 check failed at line 800
FATAL: abort() (SIGABRT) on thread 7848
    #0 0x00007ff903ee4328 libc.prx+0x44328
  stack return address candidates:
    [rsp+0x8] 0x00007ff903ee45b2 libc.prx+0x445b2
    [rsp+0x18] 0x00007ff9296bb82e ucrtbase.dll+0x7b82e
    [rsp+0x48] 0x00007ff9296bbb04 ucrtbase.dll+0x7bb04
    [rsp+0xc8] 0x00007ff9296bcad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff6c6391e09 guest_fios2_tests.exe+0x1e09
    [rsp+0x128] 0x00007ff6c63af4d7 guest_fios2_tests.exe+0x1f4d7
    [rsp+0x148] 0x00007ff92b934dc9 ntdll.dll+0x14dc9
    [rsp+0x238] 0x00007ff92b949fe1 ntdll.dll+0x29fe1
    [rsp+0x2d8] 0x00007ff92b954acd ntdll.dll+0x34acd
    [rsp+0x348] 0x00007ff6c6392400 guest_fios2_tests.exe+0x2400
    [rsp+0x378] 0x00007ff6c6393a30 guest_fios2_tests.exe+0x3a30
    [rsp+0x3a8] 0x00007ff6c63938b0 guest_fios2_tests.exe+0x38b0
    [rsp+0x428] 0x00007ff92b954c01 ntdll.dll+0x34c01
    [rsp+0x698] 0x00007ff6c639176b guest_fios2_tests.exe+0x176b
    [rsp+0x6a8] 0x00007ff6c63a0ce8 guest_fios2_tests.exe+0x10ce8
    [rsp+0x6d8] 0x00007ff6c63913ba guest_fios2_tests.exe+0x13ba
    [rsp+0x778] 0x00007ff6c6391080 guest_fios2_tests.exe+0x1080
    [rsp+0x7b8] 0x00007ff92a714f80 KERNEL32.DLL+0x14f80
--
   5/8363 Test #5147: guest_fi
```
