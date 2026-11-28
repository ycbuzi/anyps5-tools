# #26100 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45237883591
head 4f6d1435d4 merged into main bcc7c4de8c as 0478a35c7c; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 1918s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 6820; run 2: 99% tests passed, 3 tests failed out of 6820
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: vector_constant_factor_tininess

## failure output
```
6066/6820 Test #6079: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.56 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 482 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff79ffa18e0 arg=0000000000000000 self=0000000000d02270
FATAL: abort() (SIGABRT) on thread 5288
    #0 0x00007ffd94a71518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007ffd94a71725 libc.prx+0x41725
    [rsp+0x28] 0x00007ffdbabb402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffdbb08bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffdbb08cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff79ffa38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffdbd532550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff79ffa176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff79ffa1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff79ffa13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff79ffa1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffdbc0d4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffdbd55edcb ntdll.dll+0x7edcb
  all threads:
  thread 708 '': rip 0x00007ffdbd583ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000fdf748 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffdbd4eb77f ntdll.dll+0xb77f
      0x00007ffdbc0d4f80 KERNEL32.DLL+0x14f80
      0x00007ffdbd55edcb ntdll.dll+0x7edcb
  thread 4232 '': rip 0x00007ffdbd583ec4 ntdll.dll+0xa3ec4 rsp 0x00000000011df868 rbp 0x0000000000000000
--
   6/6820 Test #6079: guest_cpu_time_clocks .....................................................................................................   Passed    0.94 sec
          Start 2696: agc_driver_graphics
   7/6820 Test #2685: agc_graphics_profile_draw .................................................................................................   Passed   48.71 sec
          Start 1093: test_thread_local_destructors
   8/6820 Test #2696: agc_driver_graphics .......................................................................................................   Passed   48.62 sec
          Start  212: test_registration
   9/6820 Test #3926: guest_ces_wide ............................................................................................................   Passed   70.08 sec
          Start 6130: guest_pthread_mutex_contention
  10/6820 Test  #212: test_registration .........................................................................................................   Passed   20.87 sec
          Start  224: rebase_verify_shard_2
  11/6820 Test #3927: guest_ces_wide_module .....................................................................................................   Passed   70.17 sec
          Start  223: rebase_verify_shard_1
  12/6820 Test #1093: test_thread_local_destructors .............................................................................................   Passed   37.00 sec
3704/6820 Test #3713: vector_constant_factor_tininess ...........................................................................................***Failed    0.26 sec
f32 constant factor: v_mul_f32 v5, v6, v7 rounding toward +infinity emits no tiny product flush

          Start 3717: vector_min_max_med16
3705/6820 Test #3714: vector_fused_multiply_add .................................................................................................   Passed    0.26 sec
          Start 3718: wave32_wide_subgroup
3706/6820 Test #3715: vector_half_double_output_modifiers .......................................................................................   Passed    0.24 sec
          Start 3719: agc_shader_cache_housekeeping_plain
3707/6820 Test #3716: vector_mad_legacy .........................................................................................................   Passed    0.23 sec
          Start 3720: agc_shader_cache_housekeeping_extended
3708/6820 Test #3717: vector_min_max_med16 ......................................................................................................   Passed    0.24 sec
          Start 3721: agc_shader_cache_housekeeping_extended-long
3709/6820 Test #3718: wave32_wide_subgroup ......................................................................................................   Passed    0.25 sec
          Start 3722: agc_shader_cache_housekeeping_device
3710/6820 Test #3719: agc_shader_cache_housekeeping_plain .......................................................................................   Passed    0.36 sec
          Start 3723: agc_shader_prebuilt_discovery_plain
3711/6820 Test #3720: agc_shader_cache_housekeeping_extended ....................................................................................   Passed    0.34 sec
          Start 3724: agc_shader_prebuilt_discovery_relative
3712/6820 Test #3721: agc_shader_cache_housekeeping_extended-long ...............................................................................   Passed    0.36 sec
          Start 3725: agc_shader_prebuilt_discovery_plain-long
3713/6820 Test #3722: agc_shader_cache_housekeeping_device ......................................................................................   Passed    0.35 sec
          Start 3726: agc_shader_prebuilt_discovery_extended
3714/6820 Test #3723: agc_shader_prebuilt_discovery_plain .......................................................................................   Passed    2.11 sec
          Start 3727: agc_shader_p
```
