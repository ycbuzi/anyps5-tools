# #26040 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45120581717
head 25063d71f6 merged into main a452afa446 as d3e08aa302; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1031s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6766; run 2: 99% tests passed, 4 tests failed out of 6766
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_net_ctl

## failure output
```
6011/6766 Test #6025: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.51 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff645ad18e0 arg=0000000000000000 self=0000000000c4c060
FATAL: abort() (SIGABRT) on thread 7148
    #0 0x00007ffab72a1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffab72a1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffad780402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffad7c4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffad7c4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff645ad38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffad9e32550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff645ad176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff645ad1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff645ad13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff645ad1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffad8aa4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffad9e5edcb ntdll.dll+0x7edcb
    [rsp+0x1958] 0x00007ffad9e7ffb0 ntdll.dll+0x9ffb0
    [rsp+0x1960] 0x00007ffad9e80030 ntdll.dll+0xa0030
    [rsp+0x1968] 0x00007ffad9e7fff0 ntdll.dll+0x9fff0
    [rsp+0x1970] 0x00007ffad9e80010 ntdll.dll+0xa0010
    [rsp+0x1978] 0x00007ffad9e80030 ntdll.dll+0xa0030
    [rsp+0x1980] 0x00007ffad9e80030 ntdll.dll+0xa0030
    [rsp+0x1988] 0x00007ffad9e80070 ntdll.dll+0xa0070
--
   5/6766 Test #6025: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.89 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff645ad18e0 arg=0000000000000000 self=0000000000b79810
FATAL: abort() (SIGABRT) on thread 71748
    #0 0x00007ffab72a1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffab72a1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffad780402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffad7c4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffad7c4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff645ad38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffad9e32550 ntdll.dll+0x52550
5267/6766 Test #5274: guest_net_ctl .............................................................................................................   Passed    0.58 sec
          Start 5283: ngs2_core_pcm
5268/6766 Test #5253: guest_sce_net .............................................................................................................   Passed    2.12 sec
          Start 5284: ngs2_core_jobbuffer
5269/6766 Test #5284: ngs2_core_jobbuffer .......................................................................................................   Passed    0.35 sec
          Start 5285: ngs2_core_ps4_voice_state
5270/6766 Test #5281: ngs2_core_routing .........................................................................................................   Passed    0.79 sec
          Start 5286: ngs2_core_custom
5271/6766 Test #5285: ngs2_core_ps4_voice_state .................................................................................................   Passed    0.24 sec
          Start 5287: ngs2_custom_safety_custom_callback
5272/6766 Test #5286: ngs2_core_custom ..........................................................................................................   Passed    0.26 sec
          Start 5288: ngs2_custom_safety_upstream_callback
5273/6766 Test #5287: ngs2_custom_safety_custom_callback ........................................................................................   Passed    0.25 sec
          Start 5289: ngs2_custom_safety_configured_gain
5274/6766 Test #5288: ngs2_custom_safety_upstream_callback ......................................................................................   Passed    0.24 sec
          Start 5290: ngs2_custom_safety_routing_one_buffer
5275/6766 Test #5289: ngs2_custom_safety_configured_gain ........................................................................................   Passed    0.23 sec
          Start 5291: ngs2_custom_safety_routing_two_buffers
5276/6766 Test #5290: ngs2_custom_safety_routing_one_buffer .....................................................................................   Passed    0.25 sec
          Start 5292: ngs2_render
5277/6766 Test #5291: ngs2_custom_safety_routing_two_buffers ....................................................................................   Passed    0.22 sec
          Start 5293: ngs2_atrac9
5278/6766 Test #5283: ngs2_core_pcm .............................................................................................................   Passed    1.51 sec
          Start 5294: ngs2_vag
5279/6766 Test #5294: ngs2_vag ..................................................................................................................   Passed    0.23 sec
          Start 5295: ngs2_filter
--
 802/6766 Test #5274: guest_net_c
```
