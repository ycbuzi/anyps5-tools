# #28480 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46553189375
head 94cbbfffdf merged into main f670bccbdf as 531758e816; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 551s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7493; run 2: 99% tests passed, 3 tests failed out of 7493
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_shader_memory_coherent_atomic_loads

## failure output
```
4020/7493 Test #4025: agc_shader_memory_coherent_atomic_loads ...................................................................................***Failed    0.93 sec
pending branch capture passed
pointer table unwritten reuse passed
descriptor Phi: skipped mapped, unmapped and null reads stay null; taken unmapped reads fail
scalar cache coherence: s_buffer_load glc loads=[buffers] stores=[buffers_coherent]

          Start 4033: agc_shader_replay_tool
4021/7493 Test #4024: agc_shader_memory .........................................................................................................   Passed    1.18 sec
          Start 4034: agc_shared_write
4022/7493 Test #4034: agc_shared_write ..........................................................................................................   Passed    0.24 sec
          Start 4035: agc_shared_write_partial_collect
4023/7493 Test #4033: agc_shader_replay_tool ....................................................................................................   Passed    0.47 sec
          Start 4036: agc_shared_write_partial_collect_two_pass
4024/7493 Test #4035: agc_shared_write_partial_collect ..........................................................................................   Passed    0.12 sec
          Start 4037: agc_snapshot_copy_failure
4025/7493 Test #4037: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4038: agc_spirv_branch_targets
4026/7493 Test #4036: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.12 sec
          Start 4042: agc_spirv_failure_text
4027/7493 Test #4038: agc_spirv_branch_targets ..................................................................................................   Passed    0.10 sec
          Start 4043: agc_spirv_lds_atomic_lock
4028/7493 Test #4042: agc_spirv_failure_text ....................................................................................................   Passed    0.10 sec
          Start 4044: agc_spirv_module
4029/7493 Test #4043: agc_spirv_lds_atomic_lock .................................................................................................   Passed    0.10 sec
          Start 4045: agc_spirv_narrow_constant_store
4030/7493 Test #4044: agc_spirv_module ..........................................................................................................   Passed    0.20 sec
--
   5/7493 Test #4025: agc_shader_memory_coherent_atomic_loads ...................................................................................***Failed    0.87 sec
pending branch capture passed
pointer table unwritten reuse passed
descriptor Phi: skipped mapped, unmapped and null reads stay null; taken unmapped reads fail
scalar cache coherence: s_buffer_load glc loads=[buffers] stores=[buffers_coherent]

          Start 4349: guest_ces_unicode_module
   6/7493 Test #4349: guest_ces_unicode_module ..................................................................................................   Passed   36.66 sec
          Start 4348: guest_ces_unicode
   7/7493 Test #6929: guest_file_vector .........................................................................................................   Passed   42.87 sec
          Start 2918: agc_graphics_profile_draw
   8/7493 Test #4353: guest_ces_wide_module .....................................................................................................   Passed   43.61 sec
          Start 2929: agc_driver_graphics
6357/7493 Test #6375: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.12 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
window creation failed: DisplayWindow: Failed loading vulkan-1.dll: The specified module could not be found.
FATAL: abort() (SIGABRT) on thread 5920
    #0 0x00007ffb1edf1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffb1edf2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb40ae402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb4068bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb4068cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7f297182a video_out_host_fullscreen_tests.exe+0x182a
    [rsp+0x118] 0x00007ff7f297de7a video_out_host_fullscreen_tests.exe+0xde7a
    [rsp+0x238] 0x00007ffb430fbf5a ntdll.dll+0x1bf5a
    [rsp+0x368] 0x00007ffb43132500 ntdll.dll+0x52500
    [rsp+0x4e8] 0x00007ff7f297176b video_out_host_fullscreen_tests.exe+0x176b
    [rsp+0x4f8] 0x00007ff7f2972258 video_out_host_fullscreen_tests.exe+0x2258
    [rsp+0x528] 0x00007ff7f29713ba video_out_host_fullscreen_tests.exe+0x13ba
    [rsp+0x5c8] 0x00007ff7f2971080 video_out_host_fullscreen_tests.exe+0x1080
    [rsp+0x608] 0x00007ffb419e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x638] 0x00007ffb4315edcb ntdll.dll+0x7edcb
  all threads:
  thread 6980 '': rip 0x00007ffb43183ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000d5f698 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb430eb77f ntdll.dll+0xb77f
      0x00007ffb419e4f80 KERNEL32.DLL+0x14f80
--
   3/7493 Test #6375: video_out_host_fullscreen_failed_create ...................................................................................Exit code 0xc0000409***Exception:   0.17 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operato
```
