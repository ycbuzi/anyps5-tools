# #23477 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45308421386
head 3fc75c051f merged into main 600c76eed8 as 223dbe4962; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 890s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 6826; run 2: 99% tests passed, 3 tests failed out of 6826
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_net_dns_info
failed in one of the two runs only (not counted): guest_cpu_time_clocks guest_jxr_bitio

## failure output
```
6072/6826 Test #6085: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.53 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 506 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff6882b18e0 arg=0000000000000000 self=00000000007414d0
FATAL: abort() (SIGABRT) on thread 3280
    #0 0x00007ffccdc51518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffccdc51725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffcf27d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcf2f4bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffcf2f4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6882b38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffcf5132550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff6882b176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff6882b1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff6882b13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff6882b1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffcf44f4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffcf515edcb ntdll.dll+0x7edcb
  all threads:
  thread 6048 '': rip 0x00007ffcf5183ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000f2fc08 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffcf50eb77f ntdll.dll+0xb77f
      0x00007ffcf44f4f80 KERNEL32.DLL+0x14f80
      0x00007ffcf515edcb ntdll.dll+0x7edcb
  thread 7468 '': rip 0x00007ffcf5183ec4 ntdll.dll+0xa3ec4 rsp 0x000000000112fb28 rbp 0x0000000000000000
--
   7/6826 Test #6085: guest_cpu_time_clocks .....................................................................................................   Passed    0.96 sec
          Start 2681: agc_graphics_profile_draw
   8/6826 Test #2692: agc_driver_graphics .......................................................................................................   Passed   42.04 sec
          Start  218: test_registration
   9/6826 Test #2681: agc_graphics_profile_draw .................................................................................................   Passed   41.99 sec
          Start  230: rebase_verify_shard_2
  10/6826 Test  #230: rebase_verify_shard_2 .....................................................................................................   Passed   18.66 sec
          Start 6136: guest_pthread_mutex_contention
  11/6826 Test #3923: guest_ces_wide_module .....................................................................................................   Passed   62.42 sec
          Start  229: rebase_verify_shard_1
  12/6826 Test #3922: guest_ces_wide ............................................................................................................   Passed   62.44 sec
          Start  349: pr_overlap_branch_scan
  13/6826 Test  #218: test_registration .........................................................................................................   Passed   22.24 sec
4596/6826 Test #4604: guest_jxr_bitio ...........................................................................................................Exit code 0xc0000409***Exception:   0.59 sec
JXR bit I/O: attachment forwards original stream
FATAL: abort() (SIGABRT) on thread 6012
    #0 0x00007ffccdc51518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffccdc51725 libc.prx+0x41725
    [rsp+0x18] 0x00007ffcd1b08d5f libwinpthread-1.dll+0x8d5f
    [rsp+0x28] 0x00007ffcf27d402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffcf2f4bb04 ucrtbase.dll+0x7bb04
    [rsp+0x88] 0x00007ffcf2ee8670 ucrtbase.dll+0x18670
    [rsp+0xb8] 0x00007ffcf2f4cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff75898180a guest_jxr_bitio_tests.exe+0x180a
    [rsp+0x118] 0x00007ff758981895 guest_jxr_bitio_tests.exe+0x1895
    [rsp+0x150] 0x00007ffcf2ee8670 ucrtbase.dll+0x18670
    [rsp+0x158] 0x00007ffcd0a65be2 libSceJxr.prx+0x5be2
    [rsp+0x178] 0x00007ffccdd2f6a0 libc.prx+0x11f6a0
    [rsp+0x200] 0x00007ff758981810 guest_jxr_bitio_tests.exe+0x1810
    [rsp+0x208] 0x00007ffcf2ee86f9 ucrtbase.dll+0x186f9
    [rsp+0x238] 0x00007ff75898fc66 guest_jxr_bitio_tests.exe+0xfc66
    [rsp+0x258] 0x00007ff7589822f0 guest_jxr_bitio_tests.exe+0x22f0
    [rsp+0x3f0] 0x00007ff758981810 guest_jxr_bitio_tests.exe+0x1810
    [rsp+0x3f8] 0x00007ffccdc135f0 libc.prx+0x35f0
    [rsp+0x4e8] 0x00007ff7589907a3 guest_jxr_bitio_tests.exe+0x107a3
    [rsp+0x5a8] 0x00007ffcf5132550 ntdll.dll+0x52550
    [rsp+0x728] 0x00007ff75898176b guest_jxr_bitio_tests.exe+0x176b
    [rsp+0x738] 0x00007ff758987298 guest_jxr_bitio_tests.exe+0x7298
--
   4/6826 Test #4604: guest_jxr_bitio ...........................................................................................................   Passed    0.45 sec
          Start 3923: guest_ces_wide_module
   5/6826 Test #3616: agc_shader_replay_requests ................................................................................................   Passed    0.24 sec
          Start 3922: guest_ces_wide
   6/6826 Test #2973: agc_driver_pm4_replay .....................................................................................................   Passed    0.51 sec
          Start 2692: agc_driver_graphics
   7/6826 Test #6085: guest_cpu_time_clocks .....................................................................................................   Passed    0.96 sec
          Start 2681: agc_graphics_profile_draw
   8/6826 Test #2692: agc_driver_graphics ............................................
```
