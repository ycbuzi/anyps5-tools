# #28915 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47389518847
head a3d9d02ff6 merged into main 82a605ad2c as 0f0fe0d82e; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1229s, failed targets 0; run 1: 99% tests passed, 65 tests failed out of 7630; run 2: 99% tests passed, 67 tests failed out of 7630
failing on main too: none
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9
failed in one of the two runs only (not counted): guest_libc_threads guest_net_ctl

## failure output
```
1446/7630 Test #1445: guest_libc_threads ........................................................................................................   Passed    0.39 sec
          Start 1448: guest_std_thread_hardware_concurrency
1447/7630 Test #1448: guest_std_thread_hardware_concurrency .....................................................................................   Passed    0.05 sec
          Start 1449: guest_libcxx_thread_state
1448/7630 Test #1168: test_thread_local_destructors_shard_3 .....................................................................................   Passed   13.86 sec
          Start 1450: guest_libc_shared_mutex
1449/7630 Test #1449: guest_libcxx_thread_state .................................................................................................   Passed    0.06 sec
          Start 1451: guest_sce_v2_timespec64
1450/7630 Test #1451: guest_sce_v2_timespec64 ...................................................................................................   Passed    0.04 sec
          Start 1452: guest_libc_static_imports
1451/7630 Test #1450: guest_libc_shared_mutex ...................................................................................................   Passed    0.08 sec
          Start 1453: guest_sce_v2_at_thread_exit
1452/7630 Test #1452: guest_libc_static_imports .................................................................................................   Passed    0.06 sec
          Start 1454: guest_wcscmp_boundary
1453/7630 Test #1454: guest_wcscmp_boundary .....................................................................................................   Passed    0.04 sec
          Start 1455: guest_wide_compare_blocks
1454/7630 Test #1453: guest_sce_v2_at_thread_exit ...............................................................................................   Passed    0.16 sec
          Start 1456: guest_fiopen
1455/7630 Test #1455: guest_wide_compare_blocks .................................................................................................   Passed    0.09 sec
          Start 1457: guest_working_directory
1456/7630 Test #1456: guest_fiopen ..............................................................................................................   Passed    0.05 sec
          Start 1458: guest_strlcat_boundary
1457/7630 Test #1457: guest_working_directory ...................................................................................................   Passed    0.04 sec
          Start 1459: guest_realpath
1458/7630 Test #1458: guest_strlcat_boundary ....................................................................................................   Passed    0.04 sec
          Start 1460: guest_strxfrm_boundary
--
1258/7630 Test #1445: guest_libc_threads ........................................................................................................Exit code 0xc0000409***Exception:   0.97 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 554 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff69cbd2990 arg=0000000000bff600 self=00000002000001e0
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff69cbd2990 arg=0000000000bff628 self=00000002000003a0
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff69cbd2990 arg=0000000000bff650 self=0000000200000560
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff69cbd2990 arg=0000000000bff678 self=0000000200000720
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff69cbd2990 arg=0000000000bff6a0 self=00000002000008e0
PASS CRT lifecycle: five concurrent exit codes, full return width, identity, parent/child isolation, two destructor passes, key deletion
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff69cbd1990 arg=0000000000bffa10 self=0000000200000aa0
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff69cbd1880 arg=0000000000000000 self=0000000200000c60
FATAL: abort() (SIGABRT) on thread 25728
    #0 0x00007ff89d422ba8 libc.prx+0x42ba8
6017/7630 Test #6029: guest_net_ctl .............................................................................................................   Passed    0.42 sec
          Start 6037: ngs2_core_render
6018/7630 Test #6020: net_epoll_lifetime_delete .................................................................................................   Passed    0.64 sec
          Start 6038: ngs2_core_pcm
6019/7630 Test #6036: ngs2_core_routing .........................................................................................................   Passed    0.60 sec
          Start 6039: ngs2_core_jobbuffer
6020/7630 Test #6039: ngs2_core_jobbuffer .......................................................................................................   Passed    0.09 sec
          Start 6040: ngs2_core_ps4_voice_state
6021/7630 Test #6040: ngs2_core_ps4_voice_state .................................................................................................   Passed    0.05 sec
          Start 6041: ngs2_core_custom
6022/7630 Test #6041: ngs2_core_custom ..........................................................................................................   Passed    0.06 sec
          Start 6042: ngs2_custom_safety_custom_callback
6023/7630 Test #6042: ngs2_custom_safety_custom_callback ........................................................................................   Passed    0.05 sec
          Start 6043: ngs2_custom_safety_upstream_callback
6024/7630 Test #6043: ngs2_custom_safety_upstream_callback .............................................................................
```
