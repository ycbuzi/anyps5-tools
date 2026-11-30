# #25470 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head 333da9d092 merged into main b3c7769bc5 as bfe3251ebd; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 2520s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7488; run 2: 99% tests passed, 2 tests failed out of 7488
failing on main too: none
new failures: guest_np_manager
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
5970/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 520 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 7520
    #0 0x00007ffd07cd1f18 libc.prx+0x41f18
    #1 0x00007ffd07ec05c1 libc.prx+0x2305c1
    #2 0x0000000000dfe530
  stack return address candidates:
    [rsp+0x8] 0x00007ffd07cd2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd07cd2110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffd33a419a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffd33a24ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff6bbeb1a9a guest_np_manager_tests.exe+0x1a9a
    [rsp+0x118] 0x00007ff6bbeb65b1 guest_np_manager_tests.exe+0x65b1
    [rsp+0x518] 0x00007ffd3667ea31 ntdll.dll+0x1ea31
    [rsp+0x648] 0x00007ffd36681cd4 ntdll.dll+0x21cd4
    [rsp+0x6b8] 0x00007ffd3672daf2 ntdll.dll+0xcdaf2
    [rsp+0x708] 0x00007ffd366e7c58 ntdll.dll+0x87c58
    [rsp+0x758] 0x00007ffd366c052d ntdll.dll+0x6052d
    [rsp+0x868] 0x00007ffd24c98d5f libwinpthread-1.dll+0x8d5f
    [rsp+0x898] 0x00007ffd3667e604 ntdll.dll+0x1e604
    [rsp+0x958] 0x00007ffd3667e744 ntdll.dll+0x1e744
    [rsp+0x9d0] 0x00007ffd33992ac0 ucrtbase.dll+0x12ac0
    [rsp+0x9e8] 0x00007ffd3667e604 ntdll.dll+0x1e604
    [rsp+0xa28] 0x00007ffd3667e744 ntdll.dll+0x1e744
--
   2/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.22 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 544 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 120436
    #0 0x00007ffd07cd1f18 libc.prx+0x41f18
    #1 0x00007ffd07ec05c1 libc.prx+0x2305c1
    #2 0x00000000007fe730
  stack return address candidates:
    [rsp+0x8] 0x00007ffd07cd2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd07cd2110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffd33a419a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffd33a24ad1 ucrtbase.dll+0xa4ad1
7100/7488 Test #7064: guest_webrtc_thread .......................................................................................................   Passed    1.59 sec
          Start 7129: guest_webrtc_video_frame_constructor
7101/7488 Test #7127: guest_webrtc_rtc_certificate ..............................................................................................   Passed    0.04 sec
          Start 7130: guest_webrtc_video_frame_destructor
7102/7488 Test #7128: guest_webrtc_video_frame_builder ..........................................................................................   Passed    0.04 sec
          Start 7131: guest_webrtc_video_frame_invalid
7103/7488 Test #7129: guest_webrtc_video_frame_constructor ......................................................................................   Passed    0.04 sec
          Start 7132: guest_webrtc_rtc_error
7104/7488 Test #7130: guest_webrtc_video_frame_destructor .......................................................................................   Passed    0.03 sec
          Start 7133: guest_webrtc_audio_source_options
7105/7488 Test #7131: guest_webrtc_video_frame_invalid ..........................................................................................   Passed    0.03 sec
          Start 7134: guest_webrtc_rtp_extension
7106/7488 Test #7132: guest_webrtc_rtc_error ....................................................................................................   Passed    0.04 sec
          Start 7135: guest_webrtc_video_encoder_info
7107/7488 Test #7133: guest_webrtc_audio_source_options .........................................................................................   Passed    0.05 sec
          Start 7136: guest_webrtc_network_manager
7108/7488 Test #7134: guest_webrtc_rtp_extension ................................................................................................   Passed    0.04 sec
          Start 7137: guest_webrtc_platform_thread
7109/7488 Test #7135: guest_webrtc_video_encoder_info ...........................................................................................   Passed    0.04 sec
          Start 7138: guest_webrtc_i420_buffer
7110/7488 Test #7136: guest_webrtc_network_manager ..............................................................................................   Passed    0.06 sec
          Start 7139: guest_webrtc_wav_reader
7111/7488 Test #7137: guest_webrtc_platform_thread ..............................................................................................   Passed    0.07 sec
          Start 7140: guest_webrtc_i420_buffer_create_create
7112/7488 Test #7138: guest_webrtc_i420_buffer ..................................................................................................   Passed    0.04 sec
          Start 7141: guest_webrtc_i420_buffer_create_virtuals
--
 431/7488 Test #7064: guest_webrtc_thread .......................................................................................................***Failed    1.56 sec
[time] scheduler tick rai
```
