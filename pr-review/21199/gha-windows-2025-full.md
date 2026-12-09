# #21199 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48267837571
head 17133d5c71 merged into main 570abbae80 as 3a96c2dad2; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1877s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8374; run 2: 99% tests passed, 1 tests failed out of 8374
failing on main too: guest_software_version_missing
new failures: agc_formatted_buffer_once

## failure output
```
4410/8374 Test #4419: agc_formatted_buffer_once .................................................................................................***Failed    0.07 sec
formatted buffer once: 2 more formatted loads from a GPU-selected descriptor added 916 SPIR-V words to a 9128-word module

          Start 4422: frame_capture_minimize
4411/8374 Test #4421: agc_frame_capture_filter ..................................................................................................   Passed    0.11 sec
          Start 4423: frame_capture_minimize_shard_1
4412/8374 Test #4397: agc_driver_wait_timeout_report ............................................................................................   Passed    1.16 sec
          Start 4424: frame_capture_minimize_shard_2
4413/8374 Test #4370: agc_driver_ab_cpu_flips ...................................................................................................   Passed    2.53 sec
          Start 4425: agc_frame_capture
4414/8374 Test #4425: agc_frame_capture .........................................................................................................   Passed    0.12 sec
          Start 4426: agc_frame_capture_reuse
4415/8374 Test #4426: agc_frame_capture_reuse ...................................................................................................   Passed    0.27 sec
          Start 4427: agc_frame_dump_io
4416/8374 Test #4427: agc_frame_dump_io .........................................................................................................   Passed    0.05 sec
          Start 4428: agc_frame_limit
4417/8374 Test #4428: agc_frame_limit ...........................................................................................................   Passed    0.12 sec
          Start 4429: agc_gcn_color_target
4418/8374 Test #4429: agc_gcn_color_target ......................................................................................................   Passed    0.06 sec
          Start 4430: agc_gcn_decode
4419/8374 Test #4430: agc_gcn_decode ............................................................................................................   Passed    0.04 sec
          Start 4431: agc_gcn_ds_decode
4420/8374 Test #4431: agc_gcn_ds_decode .........................................................................................................   Passed    0.03 sec
          Start 4432: agc_gcn_image_format
4421/8374 Test #4432: agc_gcn_image_format ......................................................................................................   Passed    0.03 sec
          Start 4433: agc_gcn_memory_decode
--
   3/8374 Test #4419: agc_formatted_buffer_once .................................................................................................***Failed    0.08 sec
formatted buffer once: 2 more formatted loads from a GPU-selected descriptor added 916 SPIR-V words to a 9128-word module

          Start  972: test_executable_manifests
   4/8374 Test #3823: agc_driver_pm4_replay .....................................................................................................   Passed    0.42 sec
          Start  203: performance_bisect
   5/8374 Test   #30: pr_overlap_tools ..........................................................................................................   Passed   20.20 sec
          Start 7785: guest_file_vector_large_writes
   6/8374 Test   #43: progress_prs ..............................................................................................................   Passed   24.24 sec
          Start  193: conventions_function_bodies_shard_3
   7/8374 Test  #203: performance_bisect ........................................................................................................   Passed   24.33 sec
          Start  957: frame_replay_compare
   8/8374 Test  #972: test_executable_manifests .................................................................................................   Passed   25.66 sec
7659/8374 Test #7690: guest_software_version_missing ............................................................................................Exit code 0xc0000409***Exception:   0.16 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 554 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
FATAL: abort() (SIGABRT) on thread 7544
    #0 0x00007ff937417be8 libc.prx+0x47be8
    #1 0x00007ff93763e779 libc.prx+0x26e779
    #2 0x00000000013ff950
  stack return address candidates:
    [rsp+0x8] 0x00007ff937417e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ff95a3b32d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007ff95a3f19a9 ucrtbase.dll+0xc19a9
    [rsp+0xc8] 0x00007ff95a3d4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff6528a3495 guest_software_version_tests.exe+0x3495
    [rsp+0x1b8] 0x00007ff95d055d26 ntdll.dll+0x15d26
    [rsp+0x278] 0x00007ff95a3443a1 ucrtbase.dll+0x143a1
    [rsp+0x378] 0x00007ff6528a176b guest_software_version_tests.exe+0x176b
    [rsp+0x388] 0x00007ff6528a1948 guest_software_version_tests.exe+0x1948
    [rsp+0x3b8] 0x00007ff6528a13ba guest_software_version_tests.exe+0x13ba
    [rsp+0x458] 0x00007ff6528a1080 guest_software_version_tests.exe+0x1080
    [rsp+0x498] 0x00007ff95aefdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x4c8] 0x00007ff95d07f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 5960 '': rip 0x00007ff95d1a5f04 ntdll.dll+0x165f04 rsp 0x000000000192fc08 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff95d0c4945 ntdll.dll+0x84945
      0x00007ff95aefdd37 KERNEL32.DLL+0x2dd37
--
   1/8374 Test #7690: guest_software_version_missing ..........................................
```
