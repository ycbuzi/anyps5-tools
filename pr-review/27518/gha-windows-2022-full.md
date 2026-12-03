# #27518 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47083020700
head 3fea0adad5 merged into main 6bca7f558a as 0e1efd9e08; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1483s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7523; run 2: 99% tests passed, 4 tests failed out of 7523
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_cpu_time_clocks
failed in one of the two runs only (not counted): guest_job_manager_worker_spin_scale_0.1

## failure output
```
6716/7523 Test #6736: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.41 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 504 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff62e8e18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 5744
    #0 0x00007ff977f32398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ff977f325a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff99d50402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff99d8abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff99d8acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff62e8e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff99fe72550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff62e8e176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff62e8e1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff62e8e13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff62e8e1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff99f914f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff99fe9edcb ntdll.dll+0x7edcb
  all threads:
  thread 2616 '': rip 0x00007ff99fec3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000123f448 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff99fe2b77f ntdll.dll+0xb77f
      0x00007ff99f914f80 KERNEL32.DLL+0x14f80
      0x00007ff99fe9edcb ntdll.dll+0x7edcb
  thread 7964 '': rip 0x00007ff99fec3ec4 ntdll.dll+0xa3ec4 rsp 0x000000000143fb88 rbp 0x0000000000000000
--
   5/7523 Test #6736: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.91 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff62e8e18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 122280
    #0 0x00007ff977f32398 libc.prx+0x42398
  stack return address candidates:
    [rsp+0x8] 0x00007ff977f325a5 libc.prx+0x425a5
    [rsp+0x28] 0x00007ff99d50402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff99d8abb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff99d8acad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff62e8e38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff99fe72550 ntdll.dll+0x52550
4837/7523 Test #4837: guest_job_manager_worker_spin_scale_0.1 ...................................................................................   Passed    4.47 sec
          Start 4857: jsc_wtf_string_search
4838/7523 Test #4856: jsc_placement_new .........................................................................................................   Passed    0.11 sec
          Start 4858: jsc_wtf_random
4839/7523 Test #4857: jsc_wtf_string_search .....................................................................................................   Passed    0.12 sec
          Start 4859: jsc_wtf_base64
4840/7523 Test #4859: jsc_wtf_base64 ............................................................................................................   Passed    0.12 sec
          Start 4860: jsc_wtf_url
4841/7523 Test #4838: guest_job_manager_worker_spin_scale_10 ....................................................................................   Passed    4.46 sec
          Start 4861: jsc_wtf_file_system
4842/7523 Test #4858: jsc_wtf_random ............................................................................................................   Passed    0.22 sec
          Start 4862: guest_jsc_trivial_returns
4843/7523 Test #4860: jsc_wtf_url ...............................................................................................................   Passed    0.14 sec
          Start 4863: jsc_wtf_helpers
4844/7523 Test #4861: jsc_wtf_file_system .......................................................................................................   Passed    0.15 sec
          Start 4864: jsc_wtf_page_block
4845/7523 Test #4862: guest_jsc_trivial_returns .................................................................................................   Passed    0.15 sec
          Start 4865: jsc_script_call_argument_handler
4846/7523 Test #4863: jsc_wtf_helpers ...........................................................................................................   Passed    0.13 sec
          Start 4866: jsc_inspector_accessors
4847/7523 Test #4864: jsc_wtf_page_block ........................................................................................................   Passed    0.14 sec
          Start 4867: jsc_cell_call_data
4848/7523 Test #4865: jsc_script_call_argument_handler ..........................................................................................   Passed    0.14 sec
          Start 4868: jsc_inspector_enum_parsing
4849/7523 Test #4866: jsc_inspector_accessors ...................................................................................................   Passed    0.14 sec
          Start 4869: jsc_wtf_cpu_time
--
 165/7523 Test #4837: guest_job_manager_wo
```
