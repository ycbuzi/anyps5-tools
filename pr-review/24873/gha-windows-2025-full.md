# #24873 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45517695820
head 4f72fad6ec merged into main fc54d18d8d as 923d952e23; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 1199s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 6958; run 2: 99% tests passed, 2 tests failed out of 6958
failing on main too: guest_icu_utf_conversions
new failures: nkwebkit_registrabledomain

## failure output
```
4397/6958 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 516 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4413: guest_job_manager_worker_spin_scale_10
4398/6958 Test #4411: guest_job_manager_concurrent_wait .........................................................................................   Passed    0.61 sec
          Start 4414: jpeg_external_toolchain
4399/6958 Test #4404: guest_job_manager_worker_spin .............................................................................................   Passed    4.37 sec
          Start 4415: decoder_jpeg
4400/6958 Test #4415: decoder_jpeg ..............................................................................................................   Passed    0.02 sec
          Start 4416: guest_jpeg_dec_delete
4401/6958 Test #4416: guest_jpeg_dec_delete .....................................................................................................   Passed    0.02 sec
          Start 4417: guest_jpeg_dec_delete_stream
4402/6958 Test #4417: guest_jpeg_dec_delete_stream ..............................................................................................   Passed    0.01 sec
          Start 4418: guest_jpeg_dec_delete_nid
4403/6958 Test #4418: guest_jpeg_dec_delete_nid .................................................................................................   Passed    0.01 sec
          Start 4419: guest_jpeg_dec_delete_stream_nid
4404/6958 Test #4419: guest_jpeg_dec_delete_stream_nid ..........................................................................................   Passed    0.01 sec
          Start 4420: guest_jpeg_input_extent
4405/6958 Test #4420: guest_jpeg_input_extent ...................................................................................................   Passed    0.06 sec
          Start 4421: guest_jpeg_dec
4406/6958 Test #4421: guest_jpeg_dec ............................................................................................................   Passed    0.02 sec
          Start 4422: guest_jpeg_dec_input_control
4407/6958 Test #4422: guest_jpeg_dec_input_control ..............................................................................................   Passed    0.07 sec
          Start 4423: guest_jpeg_dec_y8
4408/6958 Test #4423: guest_jpeg_dec_y8 .........................................................................................................   Passed    0.02 sec
--
   4/6958 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 525 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start  235: rebase_verify_shard_2
   5/6958 Test  #223: test_registration .........................................................................................................   Passed   25.89 sec
          Start   35: progress_prs
   6/6958 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   25.23 sec
          Start  233: rebase_verify
   7/6958 Test   #35: progress_prs ..............................................................................................................   Passed   16.10 sec
          Start  234: rebase_verify_shard_1
   8/6958 Test #3982: guest_ces_wide_module .....................................................................................................   Passed   57.05 sec
          Start  187: conventions_function_bodies_shard_11
5210/6958 Test #5219: nkwebkit_registrabledomain ................................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[libc] unhandled exception 'St13runtime_error' thrown from 00007ffecca9feee
terminate called after throwing an instance of 'std::runtime_error'
  what():  uidna_openUTS46_nid_postfix not implemented
FATAL: abort() (SIGABRT) on thread 4172
    #0 0x00007ffecc921dd8 libc.prx+0x41dd8
    #1 0x00007ffeccaec5c1 libc.prx+0x20c5c1
    #2 0x00000000007fed90
  stack return address candidates:
    [rsp+0x8] 0x00007ffecc921fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffecc921fd0 libc.prx+0x41fd0
    [rsp+0x38] 0x00007ffef10419a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ffecca9feee libc.prx+0x1bfeee
    [rsp+0xb8] 0x00007ffef1024ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe0] 0x00007ffecca9feee libc.prx+0x1bfeee
    [rsp+0xe8] 0x00007ffecca025b2 libc.prx+0x1225b2
    [rsp+0x138] 0x00007ffecca02570 libc.prx+0x122570
    [rsp+0x148] 0x00007ffecc9fc05c libc.prx+0x11c05c
    [rsp+0x150] 0x00007f
```
