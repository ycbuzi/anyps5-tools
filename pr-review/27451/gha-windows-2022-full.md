# #27451 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46967579440
head 50c07b6794 merged into main 4131f5185a as 593aa1d703; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1164s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7500; run 2: 99% tests passed, 4 tests failed out of 7500
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): agc_driver_wait_timeout_report

## failure output
```
3796/7500 Test #3784: agc_driver_wait_timeout_report ............................................................................................   Passed    1.35 sec
          Start 3807: agc_frame_capture_reuse
3797/7500 Test #3806: agc_frame_capture .........................................................................................................   Passed    0.23 sec
          Start 3808: agc_frame_dump_io
3798/7500 Test #3804: agc_frame_capture_filter ..................................................................................................   Passed    0.35 sec
          Start 3809: agc_frame_limit
3799/7500 Test #3809: agc_frame_limit ...........................................................................................................   Passed    0.15 sec
          Start 3810: agc_gcn_color_target
3800/7500 Test #3808: agc_frame_dump_io .........................................................................................................   Passed    0.28 sec
          Start 3811: agc_gcn_decode
3801/7500 Test #3807: agc_frame_capture_reuse ...................................................................................................   Passed    0.52 sec
          Start 3812: agc_gcn_vop3_compare_true
3802/7500 Test #3811: agc_gcn_decode ............................................................................................................   Passed    0.12 sec
          Start 3813: agc_goto_junction_descriptor
3803/7500 Test #3810: agc_gcn_color_target ......................................................................................................   Passed    0.16 sec
          Start 3814: agc_goto_junction_guards
3804/7500 Test #3812: agc_gcn_vop3_compare_true .................................................................................................   Passed    0.13 sec
          Start 3815: agc_gpu_trace_capacity_small
3805/7500 Test #3813: agc_goto_junction_descriptor ..............................................................................................   Passed    0.12 sec
          Start 3816: agc_gpu_trace_capacity_large
3806/7500 Test #3814: agc_goto_junction_guards ..................................................................................................   Passed    0.13 sec
          Start 3817: agc_graphics_pipeline_library
3807/7500 Test #3817: agc_graphics_pipeline_library .............................................................................................   Passed    0.01 sec
          Start 3818: agc_guard_spans
3808/7500 Test #3818: agc_guard_spans ...........................................................................................................   Passed    0.25 sec
          Start 3819: agc_guarded_memory_loads
--
 515/7500 Test #3784: agc_driver_wait_timeout_report ............................................................................................***Failed    5.76 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 490 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[gpu] queue 0x0 WAIT_REG_MEM at 0x7ff6267b7180 timed out after 20ms (function 3 ref 0x2 mask 0xffffffff value 0xff437a96)
[gpu]   earlier write by queue 0x0 opcode 0x37 at 0x7ff6267b7180+0x4 (40 in the write history, the last of value 0x28)
[gpu]   earlier write by queue 0x0 opcode 0x49 at 0x7ff6267b7180+0x8 (2 in the write history)
[gpu]   later in this submission: WRITE_DATA at 0x7ff6267b7140+0x4 value 0x1
[gpu]   draw pipeline: 0 outstanding, writes it 0, queued label none 0x0; draw finisher busy 0; this worker holds 0 deferred labels
[gpu]   no submit call is waiting to be accepted
[gpu]   preceding packet WRITE_DATA 00100200 267b7180 00007ff6 00000001
[gpu]   preceding packet WRITE_DATA 00100200 267b7180 00007ff6 00000002
[gpu]   preceding packet WRITE_DATA 00100200 267b7180 00007ff6 00000003
[gpu]   preceding packet WRITE_DATA 00100200 267b7180 00007ff6 00000004
6694/7500 Test #6714: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.35 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 489 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff614ba18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7500
    #0 0x00007ffbf86a1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffbf86a2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc293e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc29aebb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc29aecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff614ba38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffc2bdf2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff614ba176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff614ba1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff614ba13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff614ba1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffc2b284f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffc2be1edcb ntdll.dll+0x7edcb
  all threads:
  thread 2340 '': rip 0x00007ffc2be43ec4 ntdll.dll+0xa3ec4 rsp 0x000000000116f538 rbp 0x0000000000000000
    sta
```
