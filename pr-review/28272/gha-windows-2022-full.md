# #28272 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46949729777
head 3b2b931f01 merged into main 5cf487d168 as 2dff0f513b; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 624s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7499; run 2: 99% tests passed, 4 tests failed out of 7499
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): audio_out2_port_buffers

## failure output
```
4284/7499 Test #4288: audio_out2_port_buffers ...................................................................................................   Passed    3.09 sec
4285/7499 Test #4300: guest_audio_out_ex_monitor_bounds .........................................................................................   Passed    0.19 sec
          Start 4301: guest_audio_out_speaker_array_info_bounds
          Start 4302: guest_audio_out2_latency_attributes_bounds
4286/7499 Test #4287: audio_out2_port_layouts ...................................................................................................   Passed    3.14 sec
          Start 4303: audio_out2_context_handles
4287/7499 Test #4301: guest_audio_out_speaker_array_info_bounds .................................................................................   Passed    0.12 sec
          Start 4304: audio_out_set_volume
4288/7499 Test #4304: audio_out_set_volume ......................................................................................................   Passed    0.09 sec
          Start 4305: guest_audio_out_outputs_bounds
4289/7499 Test #4302: guest_audio_out2_latency_attributes_bounds ................................................................................   Passed    0.21 sec
          Start 4306: guest_audio_out_volume_bounds
4290/7499 Test #4306: guest_audio_out_volume_bounds .............................................................................................   Passed    0.16 sec
          Start 4307: guest_audio_out_port_bounds
4291/7499 Test #4303: audio_out2_context_handles ................................................................................................   Passed    0.53 sec
          Start 4308: guest_audio_out_system_state_output_time_bounds
4292/7499 Test #4307: guest_audio_out_port_bounds ...............................................................................................   Passed    0.21 sec
          Start 4309: guest_audio_propagation
4293/7499 Test #4305: guest_audio_out_outputs_bounds ............................................................................................   Passed    0.48 sec
          Start 4310: guest_audiosystem_value_slots
4294/7499 Test #4310: guest_audiosystem_value_slots .............................................................................................   Passed    0.07 sec
          Start 4311: guest_audiodec
4295/7499 Test #4308: guest_audio_out_system_state_output_time_bounds ...........................................................................   Passed    0.30 sec
          Start 4312: guest_audiodec_standard_exports
4296/7499 Test #4309: guest_audio_propagation ...................................................................................................   Passed    0.30 sec
          Start 4313: guest_audiodec_lifecycle
--
 219/7499 Test #4288: audio_out2_port_buffers ...................................................................................................Exit code 0xc0000409***Exception:   2.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-4231869291.raw].
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-1461492563.raw].
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-3206705667.raw].
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-1379388592.raw].
CRITICAL: You are using the SDL disk i/o audio driver!
CRITICAL:  Writing to file [C:\Users\RUNNER~1\AppData\Local\Temp\anyps5_audio_out2_port_buffers-3155781467.raw].
6693/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.29 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7457318e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3856
    #0 0x00007ffe32851dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffe32851fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffe5723402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffe5708bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffe5708cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7457338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffe59752550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff74573176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff745731da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7457313ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff745731080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffe590a4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffe5977edcb ntdll.dll+0x7edcb
  all threads:
  thread 6280 '': rip 0x00007ffe597a3
```
