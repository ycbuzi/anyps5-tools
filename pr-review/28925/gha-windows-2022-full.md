# #28925 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47569300182
head a54b7e050d merged into main e024c32460 as ddee126067; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1801s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7924; run 2: 99% tests passed, 4 tests failed out of 7924
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
7108/7924 Test #7129: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.49 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1142 RunThread] RunThread entry=0x7ff7ac5818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6468
    #0 0x00007ffb1d012be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb1d012e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffb431d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb4308bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb4308cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7ac5838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb45b32550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7ac58176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7ac581da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7ac5813ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7ac581080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb448b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb45b5edcb ntdll.dll+0x7edcb
  all threads:
  thread 5576 '': rip 0x00007ffb45b83ec4 ntdll.dll+0xa3ec4 rsp 0x00000000014af458 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb45aeb77f ntdll.dll+0xb77f
      0x00007ffb448b4f80 KERNEL32.DLL+0x14f80
      0x00007ffb45b5edcb ntdll.dll+0x7edcb
  thread 3916 '': rip 0x00007ffb45b83ec4 ntdll.dll+0xa3ec4 rsp 0x00000000016af7e8 rbp 0x0000000000000000
--
   5/7924 Test #7129: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1142 RunThread] RunThread entry=0x7ff7ac5818e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 125508
    #0 0x00007ffb1ed52be8 libc.prx+0x42be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb1ed52e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffb431d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb4308bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb4308cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7ac5838d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb45b32550 ntdll.dll+0x52550
7494/7924 Test #7494: guest_webrtc_thread .......................................................................................................   Passed    1.76 sec
          Start 7524: guest_webrtc_log_message_stderr
7495/7924 Test #7522: guest_webrtc_rtcp_app .....................................................................................................   Passed    0.11 sec
          Start 7525: guest_webrtc_checks_check_op
7496/7924 Test #7523: guest_webrtc_log_message_output ...........................................................................................   Passed    0.11 sec
          Start 7526: guest_webrtc_checks_numbers
7497/7924 Test #7524: guest_webrtc_log_message_stderr ...........................................................................................   Passed    0.11 sec
          Start 7527: guest_webrtc_checks_invalid
7498/7924 Test #7525: guest_webrtc_checks_check_op ..............................................................................................   Passed    0.11 sec
          Start 7528: guest_webrtc_checks_no_operands
7499/7924 Test #7526: guest_webrtc_checks_numbers ...............................................................................................   Passed    0.10 sec
          Start 7529: guest_webrtc_audio_buffer
7500/7924 Test #7527: guest_webrtc_checks_invalid ...............................................................................................   Passed    0.11 sec
          Start 7530: guest_webrtc_frame_combiner
7501/7924 Test #7528: guest_webrtc_checks_no_operands ...........................................................................................   Passed    0.13 sec
          Start 7531: guest_webrtc_resampler
7502/7924 Test #7529: guest_webrtc_audio_buffer .................................................................................................   Passed    0.13 sec
          Start 7532: guest_webrtc_rtcp_remb
7503/7924 Test #7530: guest_webrtc_frame_combiner ...............................................................................................   Passed    0.11 sec
          Start 7533: guest_webrtc_rtcp_compound_packet
7504/7924 Test #7532: guest_webrtc_rtcp_remb ....................................................................................................   Passed    0.12 sec
          Start 7534: guest_webrtc_rtcp_receiver_report
7505/7924 Test #7531: guest_webrtc_resampler ....................................................................................................   Passed    0.14 sec
          Start 7535: guest_webrtc_socket_address
7506/7924 Test #7533: guest_webrtc_rtcp_compound_packet .........................................................................................   Passed    0.11 sec
   
```
