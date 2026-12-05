# #26365 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47431875697
head 4c0ddbae56 merged into main c1580d03da as c54c50d44a; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1746s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7661; run 2: 99% tests passed, 4 tests failed out of 7661
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
6846/7661 Test #6866: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff796de18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 2856
    #0 0x00007fffd6592ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffd6592dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffffa40402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffffab6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffffab6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff796de38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffffced2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff796de176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff796de1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff796de13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff796de1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffffb924f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffffcefedcb ntdll.dll+0x7edcb
  all threads:
  thread 5788 '': rip 0x00007ffffcf23ec4 ntdll.dll+0xa3ec4 rsp 0x000000000131f948 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffffce8b77f ntdll.dll+0xb77f
      0x00007ffffb924f80 KERNEL32.DLL+0x14f80
      0x00007ffffcefedcb ntdll.dll+0x7edcb
  thread 2852 '': rip 0x00007ffffcf23ec4 ntdll.dll+0xa3ec4 rsp 0x000000000151fc28 rbp 0x0000000000000000
--
   5/7661 Test #6866: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff796de18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 126840
    #0 0x00007fffd6592ba8 libc.prx+0x42ba8
  stack return address candidates:
    [rsp+0x8] 0x00007fffd6592dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffffa40402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffffab6bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffffab6cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff796de38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffffced2550 ntdll.dll+0x52550
7216/7661 Test #7231: guest_webrtc_thread .......................................................................................................   Passed    1.70 sec
          Start 7245: guest_webrtc_codec_specific_info_default
7217/7661 Test #7243: guest_webrtc_audio_codec_info .............................................................................................   Passed    0.10 sec
          Start 7246: guest_webrtc_codec_specific_info_destructor
7218/7661 Test #7245: guest_webrtc_codec_specific_info_default ..................................................................................   Passed    0.11 sec
          Start 7247: guest_webrtc_fast_int_to_buffer
7219/7661 Test #7244: guest_webrtc_codec ........................................................................................................   Passed    0.14 sec
          Start 7248: guest_webrtc_video_frame_dimensions
7220/7661 Test #7246: guest_webrtc_codec_specific_info_destructor ...............................................................................   Passed    0.12 sec
          Start 7249: guest_webrtc_time
7221/7661 Test #7247: guest_webrtc_fast_int_to_buffer ...........................................................................................   Passed    0.14 sec
          Start 7250: guest_webrtc_thread_manager
7222/7661 Test #7248: guest_webrtc_video_frame_dimensions .......................................................................................   Passed    0.13 sec
          Start 7251: guest_webrtc_current_thread_id
7223/7661 Test #7249: guest_webrtc_time .........................................................................................................   Passed    0.12 sec
          Start 7252: guest_webrtc_exp_filter
7224/7661 Test #7252: guest_webrtc_exp_filter ...................................................................................................   Passed    0.10 sec
          Start 7253: guest_webrtc_copy_on_write_buffer
7225/7661 Test #7250: guest_webrtc_thread_manager ...............................................................................................   Passed    0.21 sec
          Start 7254: guest_webrtc_rtcp_common_header
7226/7661 Test #7251: guest_webrtc_current_thread_id ............................................................................................   Passed    0.23 sec
          Start 7255: guest_webrtc_cpu_features
7227/7661 Test #7253: guest_webrtc_copy_on_write_buffer .........................................................................................   Passed    0.14 sec
          Start 7256: guest_webrtc_rtcp_pli
7228/7661 Test #7254: guest_webrtc_rtcp_common_header ...........................................................................................  
```
