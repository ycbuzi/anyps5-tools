# #28692 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47009050241
head d2962fdbe1 merged into main ac7ee4bb72 as f681a232e1; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 681s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7499; run 2: 99% tests passed, 4 tests failed out of 7499
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
6694/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.21 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6381d18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 3040
    #0 0x00007fff48271f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fff48272125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff6c2b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff6bf5bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff6bf5cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6381d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff6e872550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6381d176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6381d1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6381d13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6381d1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007fff6d854f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007fff6e89edcb ntdll.dll+0x7edcb
  all threads:
  thread 2844 '': rip 0x00007fff6e8c3ec4 ntdll.dll+0xa3ec4 rsp 0x00000000018ef608 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff6e82b77f ntdll.dll+0xb77f
      0x00007fff6d854f80 KERNEL32.DLL+0x14f80
      0x00007fff6e89edcb ntdll.dll+0x7edcb
  thread 4480 '': rip 0x00007fff6e8c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001aef998 rbp 0x0000000000000000
--
   5/7499 Test #6713: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.93 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6381d18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 120368
    #0 0x00007fff472e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fff472e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007fff6c2b402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fff6bf5bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fff6bf5cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6381d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007fff6e872550 ntdll.dll+0x52550
7074/7499 Test #7075: guest_webrtc_thread .......................................................................................................   Passed    1.76 sec
          Start 7103: guest_webrtc_rtcp_app
7075/7499 Test #7101: guest_webrtc_rtp_packet_received ..........................................................................................   Passed    0.11 sec
          Start 7104: guest_webrtc_log_message_output
7076/7499 Test #7102: guest_webrtc_rtp_transceiver_init .........................................................................................   Passed    0.13 sec
          Start 7105: guest_webrtc_log_message_stderr
7077/7499 Test #7103: guest_webrtc_rtcp_app .....................................................................................................   Passed    0.13 sec
          Start 7106: guest_webrtc_checks_check_op
7078/7499 Test #7104: guest_webrtc_log_message_output ...........................................................................................   Passed    0.13 sec
          Start 7107: guest_webrtc_checks_numbers
7079/7499 Test #7105: guest_webrtc_log_message_stderr ...........................................................................................   Passed    0.12 sec
          Start 7108: guest_webrtc_checks_invalid
7080/7499 Test #7106: guest_webrtc_checks_check_op ..............................................................................................   Passed    0.11 sec
          Start 7109: guest_webrtc_checks_no_operands
7081/7499 Test #7108: guest_webrtc_checks_invalid ...............................................................................................   Passed    0.10 sec
          Start 7110: guest_webrtc_audio_buffer
7082/7499 Test #7107: guest_webrtc_checks_numbers ...............................................................................................   Passed    0.13 sec
          Start 7111: guest_webrtc_frame_combiner
7083/7499 Test #7109: guest_webrtc_checks_no_operands ...........................................................................................   Passed    0.12 sec
          Start 7112: guest_webrtc_resampler
7084/7499 Test #7110: guest_webrtc_audio_buffer .................................................................................................   Passed    0.12 sec
          Start 7113: guest_webrtc_rtcp_remb
7085/7499 Test #7111: guest_webrtc_frame_combiner ...............................................................................................   Passed    0.13 sec
          Start 7114: guest_webrtc_rtcp_compound_packet
7086/7499 Test #7112: guest_webrtc_resampler ....................................................................................................   Passed    0.14 sec
          S
```
