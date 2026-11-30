# #26365 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46461643027
head 0bd2537e76 merged into main 9a1d772cf1 as 4ab375dd1c; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1497s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7496; run 2: 99% tests passed, 4 tests failed out of 7496
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
6691/7496 Test #6710: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.53 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 495 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff61af618e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 4332
    #0 0x00007ffa3a931f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffa3a932125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa6b9c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa6c14bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa6c14cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff61af638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa6e332550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff61af6176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff61af61da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff61af613ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff61af61080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffa6c374f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffa6e35edcb ntdll.dll+0x7edcb
  all threads:
  thread 4452 '': rip 0x00007ffa6e383ec4 ntdll.dll+0xa3ec4 rsp 0x000000000164fc18 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa6e2eb77f ntdll.dll+0xb77f
      0x00007ffa6c374f80 KERNEL32.DLL+0x14f80
      0x00007ffa6e35edcb ntdll.dll+0x7edcb
  thread 4844 '': rip 0x00007ffa6e383ec4 ntdll.dll+0xa3ec4 rsp 0x000000000184f7d8 rbp 0x0000000000000000
--
   5/7496 Test #6710: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff61af618e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 124652
    #0 0x00007ffa45b01f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffa45b02125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffa6b9c402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffa6c14bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffa6c14cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff61af638d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffa6e332550 ntdll.dll+0x52550
7062/7496 Test #7072: guest_webrtc_thread .......................................................................................................   Passed    1.75 sec
          Start 7097: guest_webrtc_rtcp_pli
7063/7496 Test #7095: guest_webrtc_rtcp_common_header ...........................................................................................   Passed    0.10 sec
          Start 7098: guest_webrtc_rtp_packet_received
7064/7496 Test #7096: guest_webrtc_cpu_features .................................................................................................   Passed    0.11 sec
          Start 7099: guest_webrtc_rtp_transceiver_init
7065/7496 Test #7097: guest_webrtc_rtcp_pli .....................................................................................................   Passed    0.11 sec
          Start 7100: guest_webrtc_rtcp_app
7066/7496 Test #7098: guest_webrtc_rtp_packet_received ..........................................................................................   Passed    0.13 sec
          Start 7101: guest_webrtc_log_message_output
7067/7496 Test #7099: guest_webrtc_rtp_transceiver_init .........................................................................................   Passed    0.12 sec
          Start 7102: guest_webrtc_log_message_stderr
7068/7496 Test #7100: guest_webrtc_rtcp_app .....................................................................................................   Passed    0.11 sec
          Start 7103: guest_webrtc_checks_check_op
7069/7496 Test #7101: guest_webrtc_log_message_output ...........................................................................................   Passed    0.12 sec
          Start 7104: guest_webrtc_checks_numbers
7070/7496 Test #7102: guest_webrtc_log_message_stderr ...........................................................................................   Passed    0.11 sec
          Start 7105: guest_webrtc_checks_invalid
7071/7496 Test #7103: guest_webrtc_checks_check_op ..............................................................................................   Passed    0.13 sec
          Start 7106: guest_webrtc_checks_no_operands
7072/7496 Test #7104: guest_webrtc_checks_numbers ...............................................................................................   Passed    0.10 sec
          Start 7107: guest_webrtc_audio_buffer
7073/7496 Test #7105: guest_webrtc_checks_invalid ...............................................................................................   Passed    0.11 sec
          Start 7108: guest_webrtc_frame_combiner
7074/7496 Test #7106: guest_webrtc_checks_no_operands ...........................................................................................   Passed    0.11 sec
  
```
