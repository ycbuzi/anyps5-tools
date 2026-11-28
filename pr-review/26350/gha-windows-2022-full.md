# #26350 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45253606457
head 68a364e68c merged into main 47d328f1c4 as da963a3960; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 866s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 6810; run 2: 99% tests passed, 4 tests failed out of 6810
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_net_ctl

## failure output
```
6055/6810 Test #6069: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.22 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 494 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff65dc118e0 arg=0000000000000000 self=000000000085c060
FATAL: abort() (SIGABRT) on thread 7416
    #0 0x00007ffb01b71518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffb01b71725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffb240f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb2462bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb2462cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff65dc138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb26972550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff65dc1176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff65dc11da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff65dc113ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff65dc11080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb24864f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb2699edcb ntdll.dll+0x7edcb
  all threads:
  thread 2072 '': rip 0x00007ffb269c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000c0f768 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb2692b77f ntdll.dll+0xb77f
      0x00007ffb24864f80 KERNEL32.DLL+0x14f80
      0x00007ffb2699edcb ntdll.dll+0x7edcb
  thread 5900 '': rip 0x00007ffb269c3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000ebf7f8 rbp 0x0000000000000000
--
   5/6810 Test #6069: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.92 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff65dc118e0 arg=0000000000000000 self=000000000154cc50
FATAL: abort() (SIGABRT) on thread 57176
    #0 0x00007ffaff071518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffaff071725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffb240f402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb2462bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb2462cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff65dc138d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb26972550 ntdll.dll+0x52550
5309/6810 Test #5316: guest_net_ctl .............................................................................................................   Passed    0.58 sec
          Start 5325: ngs2_core_pcm
5310/6810 Test #5295: guest_sce_net .............................................................................................................   Passed    2.23 sec
          Start 5326: ngs2_core_jobbuffer
5311/6810 Test #5323: ngs2_core_routing .........................................................................................................   Passed    0.70 sec
          Start 5327: ngs2_core_ps4_voice_state
5312/6810 Test #5326: ngs2_core_jobbuffer .......................................................................................................   Passed    0.26 sec
          Start 5328: ngs2_core_custom
5313/6810 Test #5327: ngs2_core_ps4_voice_state .................................................................................................   Passed    0.24 sec
          Start 5329: ngs2_custom_safety_custom_callback
5314/6810 Test #5328: ngs2_core_custom ..........................................................................................................   Passed    0.25 sec
          Start 5330: ngs2_custom_safety_upstream_callback
5315/6810 Test #5329: ngs2_custom_safety_custom_callback ........................................................................................   Passed    0.24 sec
          Start 5331: ngs2_custom_safety_configured_gain
5316/6810 Test #5330: ngs2_custom_safety_upstream_callback ......................................................................................   Passed    0.24 sec
          Start 5332: ngs2_custom_safety_routing_one_buffer
5317/6810 Test #5331: ngs2_custom_safety_configured_gain ........................................................................................   Passed    0.23 sec
          Start 5333: ngs2_custom_safety_routing_two_buffers
5318/6810 Test #5332: ngs2_custom_safety_routing_one_buffer .....................................................................................   Passed    0.23 sec
          Start 5334: ngs2_render
5319/6810 Test #5333: ngs2_custom_safety_routing_two_buffers ....................................................................................   Passed    0.23 sec
          Start 5335: ngs2_atrac9
5320/6810 Test #5325: ngs2_core_pcm .............................................................................................................   Passed    1.56 sec
          Start 5336: ngs2_vag
5321/6810 Test #5336: ngs2_vag ..................................................................................................................   Passed    0.24 sec
          Start 5337: ngs2_filter
--
 820/6810 Test #53
```
