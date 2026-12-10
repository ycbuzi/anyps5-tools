# #19710 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48440307028
head 96f2d045f9 merged into main d17a5e5c03 as 47e29b6407; runner win25-vs2026 20261207.335.1; WinLibs GCC 15.2.0
build rc 1 in 2491s, failed targets 1; run 1: 99% tests passed, 2 tests failed out of 8407; run 2: 99% tests passed, 2 tests failed out of 8407
failing on main too: windows_monitorx_emulation
new failures: agc_shader_mode_register

## build errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/RdnaDecoder/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/ControlFlow/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/IntermediateRepresentation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Translation/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/Optimization/include -ID:/a/AnyPS5/AnyPS5/core/shader/recompiler/SpirvBackend/include -ID:/a/AnyPS5/AnyPS5/3rdparty/SPIRV-Headers/include -ID:/a/AnyPS5/AnyPS5/3rdparty/glslang -O3 -DNDEBUG -std=c++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -MF core\libs\prx\libSceAgcDriver\CMakeFiles\agc_shader_mode_register_tests.dir\tests\ShaderModeRegisters.cpp.obj.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_mode_register_tests.dir/tests/ShaderModeRegisters.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceAgcDriver/tests/ShaderModeRegisters.cpp:618:6: error: too many initializers for 'std::__array_traits<main()::Check, 25>::_Type' {aka 'main()::Check [25]'}
  618 |     }};
      |      ^
[5944/12851] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shader_memory_tests.dir/Graphics/src/GuestTextureResource.cpp.obj
[5945/12851] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_shared_write_tests.dir/tests/SharedWrites.cpp.obj
[5946/12851] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/agc_snapshot_copy_failure_tests.dir/tests/SnapshotCopyFailure.cpp.obj
```

## failure output
```
4728/8407 Test #4741: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 4743: agc_shader_replay_tool
4729/8407 Test #4743: agc_shader_replay_tool ....................................................................................................   Passed    0.48 sec
          Start 4744: agc_shared_write
4730/8407 Test #4744: agc_shared_write ..........................................................................................................   Passed    0.08 sec
          Start 4745: agc_shared_write_partial_collect
4731/8407 Test #4745: agc_shared_write_partial_collect ..........................................................................................   Passed    0.04 sec
          Start 4746: agc_shared_write_partial_collect_two_pass
4732/8407 Test #4734: agc_shader_memory .........................................................................................................   Passed    0.79 sec
          Start 4747: agc_snapshot_copy_failure
4733/8407 Test #4747: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4748: agc_spirv_branch_targets
4734/8407 Test #4746: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.04 sec
          Start 4752: agc_spirv_failure_text
4735/8407 Test #4748: agc_spirv_branch_targets ..................................................................................................   Passed    0.02 sec
          Start 4753: agc_spirv_lds_atomic_lock
4736/8407 Test #4752: agc_spirv_failure_text ....................................................................................................   Passed    0.02 sec
          Start 4754: agc_spirv_module
4737/8407 Test #4753: agc_spirv_lds_atomic_lock .................................................................................................   Passed    0.02 sec
          Start 4755: agc_spirv_narrow_constant_store
4738/8407 Test #4735: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    0.81 sec
          Start 4756: agc_spirv_narrow_constant_store_full
4739/8407 Test #4754: agc_spirv_module ..........................................................................................................   Passed    0.05 sec
          Start 4757: agc_spirv_narrow_constant_store_none
4740/8407 Test #4755: agc_spirv_narrow_constant_store ...........................................................................................   Passed    0.05 sec
          Start 4758: agc_spirv_subvector_loop_begin
--
   1/8407 Test #4741: agc_shader_mode_register ..................................................................................................***Not Run   0.00 sec
          Start 3848: agc_driver_pm4_replay
          Start 4742: agc_shader_replay_requests
          Start 7814: guest_file_vector_large_writes
   2/8407 Test #4742: agc_shader_replay_requests ................................................................................................   Passed    0.02 sec
          Start 7815: guest_file_vector_large_limits
   3/8407 Test #2052: windows_monitorx_emulation ................................................................................................***Exception: SegFault  0.11 sec

FATAL: unhandled exception 0xc0000005 on thread 9344 ''
  rip 0x000000fc00200fed
  read of 0xffffffffffffffff
  rax 0000000000000000 rbx 0000000040000000 rcx 000000fc00200fed rdx 0123456789abcdef
  rsi 00000000013ff790 rdi 00000000013ff7c0 rbp 00007ffaebcb3dd0 rsp 00000000013ff658
2053/8407 Test #2052: windows_monitorx_emulation ................................................................................................***Exception: SegFault  0.10 sec

FATAL: unhandled exception 0xc0000005 on thread 8932 ''
  rip 0x000000fc00200fed
  read of 0xffffffffffffffff
  rax 0000000000000000 rbx 0000000040000000 rcx 000000fc00200fed rdx 0123456789abcdef
  rsi 00000000005ffa60 rdi 00000000005ffa90 rbp 00007ffaebcb3dd0 rsp 00000000005ff928
  r8  1111222233334444 r9  5555666677778888 r10 9999aaaabbbbcccc r11 ddddeeeeffff0000
  r12 00007ffaebccb7d0 r13 0000000000000000 r14 000000fc00200000 r15 0000000000001000
  [rsi] 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 00007ffaead986a7
  [rdi] 0000000000000000 00007ffaead986a7 0000000000000000 0000000000000000 0000000000000002 00000000005ffae0 0000000000000000 0000000000000000
  [r12] cc0004ecf125ff48 cccccccccccccccc cccccccccccccccc cccccccccccccccc cc0004e5c125ff48 cccccccccccccccc 245c8948cccccccc 575618246c894808
  [r14] 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000
  frame pointer chain:
  stack return address candidates:
    [rsp+0x0] 0x00007ff7b446431f windows_monitorx_emulation_tests.exe+0xc431f
    [rsp+0x20] 0x00007ff7b44642c9 windows_monitorx_emulation_tests.exe+0xc42c9
    [rsp+0x38] 0x00007ffaead32ac0 ucrtbase.dll+0x12ac0
    [rsp+0x70] 0x00007ff7b445a8b1 windows_monitorx_emulation_tests.exe+0xba8b1
    [rsp+0x80] 0x00007ff7b445c5ba windows_monitorx_emulation_tests.exe+0xbc5ba
    [rsp+0xd0] 0x00007ff7b444b290 windows_monitorx_emulation_tests.exe+0xab290
    [rsp+0x170] 0x00007ffaead986a7 ucrtbase.dll+0x786a7
    [rsp+0x210] 0x00007ff7b43a176b windows_monitorx_emulation_tests.exe+0x176b
    [rsp+0x220] 0x00007ff7b43ae598 windows_monitorx_emulation_tests.exe+0xe598
    [rsp+0x250] 0x00007ff7b43a13ba windows_monitorx_emulation_tests.exe+0x13ba
    [rsp+0x2f0] 0x00007ff7b43a1080 windows_monitorx_emulation_tests.exe+0x1080
--
   3/8407 Test #2052: windows_monitorx_emulation .....................................
```
