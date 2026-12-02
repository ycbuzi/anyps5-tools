# #28003 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46949729777
head 1fefaa5a53 merged into main 5cf487d168 as d4cd7e82f5; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2658s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7498; run 2: 99% tests passed, 5 tests failed out of 7498
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): audio_out2_port_buffers guest_webrtc_thread

## failure output
```
4283/7498 Test #4287: audio_out2_port_buffers ...................................................................................................   Passed    3.07 sec
4284/7498 Test #4299: guest_audio_out_ex_monitor_bounds .........................................................................................   Passed    0.19 sec
          Start 4300: guest_audio_out_speaker_array_info_bounds
          Start 4301: guest_audio_out2_latency_attributes_bounds
4285/7498 Test #4286: audio_out2_port_layouts ...................................................................................................   Passed    3.11 sec
          Start 4302: audio_out2_context_handles
4286/7498 Test #4300: guest_audio_out_speaker_array_info_bounds .................................................................................   Passed    0.10 sec
          Start 4303: audio_out_set_volume
4287/7498 Test #4303: audio_out_set_volume ......................................................................................................   Passed    0.09 sec
          Start 4304: guest_audio_out_outputs_bounds
4288/7498 Test #4301: guest_audio_out2_latency_attributes_bounds ................................................................................   Passed    0.25 sec
          Start 4305: guest_audio_out_volume_bounds
4289/7498 Test #4305: guest_audio_out_volume_bounds .............................................................................................   Passed    0.17 sec
          Start 4306: guest_audio_out_port_bounds
4290/7498 Test #4302: audio_out2_context_handles ................................................................................................   Passed    0.50 sec
          Start 4307: guest_audio_out_system_state_output_time_bounds
4291/7498 Test #4306: guest_audio_out_port_bounds ...............................................................................................   Passed    0.21 sec
          Start 4308: guest_audio_propagation
4292/7498 Test #4304: guest_audio_out_outputs_bounds ............................................................................................   Passed    0.51 sec
          Start 4309: guest_audiosystem_value_slots
4293/7498 Test #4309: guest_audiosystem_value_slots .............................................................................................   Passed    0.08 sec
          Start 4310: guest_audiodec
4294/7498 Test #4307: guest_audio_out_system_state_output_time_bounds ...........................................................................   Passed    0.29 sec
          Start 4311: guest_audiodec_standard_exports
4295/7498 Test #4311: guest_audiodec_standard_exports ...........................................................................................   Passed    0.11 sec
          Start 4312: guest_audiodec_lifecycle
--
 223/7498 Test #4287: audio_out2_port_buffers ...................................................................................................Exit code 0xc0000409***Exception:   1.40 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-2964119467.raw].
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-783947959.raw].
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-2736998290.raw].
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-1448384985.raw].
FATAL: abort() (SIGABRT) on thread 64764
    #0 0x00007ffe4b011f18 libc.prx+0x41f18
6691/7498 Test #6712: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.59 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff729c118e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2384
    #0 0x00007ffe46511f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffe46512125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffe6d2f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe6d96bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe6d96cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff729c138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffe6fb52550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff729c1176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff729c11da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff729c113ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff729c11080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffe6ed44f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffe6fb7edcb ntdll.dll+0x7edcb
  all threads:
  thread 7024 '': rip 0x00007ffe6fba3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000b5f598 rbp 0x0000000000000000
    stack return 
```
