# #27886 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46254108751
head 8f4ad97f11 merged into main 55106ef002 as 1275fb0e83; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 757s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7444; run 2: 99% tests passed, 3 tests failed out of 7444
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_libressl_ssl_io_data
failed in one of the two runs only (not counted): guest_set_env

## failure output
```
5910/7444 Test #5271: guest_libressl_ssl_io_data ................................................................................................***Timeout  30.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 493 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 5931: guest_np_cpp_web_api_alias_intrusive_vector
5911/7444 Test #5928: guest_np_cpp_web_api_title_cloud_storage ..................................................................................   Passed    0.06 sec
          Start 5932: guest_np_cpp_web_api_binary
5912/7444 Test #5929: guest_np_cpp_web_api_alias_append .........................................................................................   Passed    0.06 sec
          Start 5933: guest_np_cpp_web_api_activities
5913/7444 Test #5931: guest_np_cpp_web_api_alias_intrusive_vector ...............................................................................   Passed    0.06 sec
          Start 5934: guest_np_cpp_web_api_account_ids
5914/7444 Test #5932: guest_np_cpp_web_api_binary ...............................................................................................   Passed    0.06 sec
          Start 5935: guest_np_cpp_web_api_session_manager
5915/7444 Test #5930: guest_np_cpp_web_api_alias_string_vector ..................................................................................   Passed    0.11 sec
          Start 5936: guest_np_cpp_web_api_matchmaking_datetime
5916/7444 Test #5933: guest_np_cpp_web_api_activities ...........................................................................................   Passed    0.07 sec
          Start 5937: guest_np_cpp_web_api_matchmaking_strings
5917/7444 Test #5934: guest_np_cpp_web_api_account_ids ..........................................................................................   Passed    0.06 sec
          Start 5938: guest_np_cpp_web_api_matchmaking_response
5918/7444 Test #5935: guest_np_cpp_web_api_session_manager ......................................................................................   Passed    0.06 sec
          Start 5939: guest_np_cpp_web_api_matches2v1
5919/7444 Test #5937: guest_np_cpp_web_api_matchmaking_strings ..................................................................................   Passed    0.06 sec
          Start 5940: guest_np_cpp_web_api_value_accessors
5920/7444 Test #5939: guest_np_cpp_web_api_matches2v1 ...........................................................................................   Passed    0.06 sec
          Start 5941: guest_np_cpp_web_api_session_manager_values
5921/7444 Test #5936: guest_np_cpp_web_api_matchmaking_datetime .................................................................................   Passed    0.13 sec
--
   8/7444 Test #5271: guest_libressl_ssl_io_data ................................................................................................***Timeout  30.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 6710: guest_pthread_mutex_contention
   9/7444 Test #6880: guest_file_vector .........................................................................................................   Passed   42.04 sec
          Start 2917: agc_driver_graphics
  10/7444 Test #6710: guest_pthread_mutex_contention ............................................................................................   Passed   23.48 sec
          Start 2906: agc_graphics_profile_draw
  11/7444 Test #4313: guest_ces_unicode .........................................................................................................   Passed   32.06 sec
          Start  241: rebase_verify_shard_2
  12/7444 Test #4314: guest_ces_unicode_module ..................................................................................................   Passed   32.43 sec
          Start  239: rebase_verify
1349/7444 Test #1344: guest_set_env .............................................................................................................Exit code 0xc0000409***Exception:   0.36 sec
fesetenv: nonempty x87 tag/TOP and instruction pointer restored
FATAL: abort() (SIGABRT) on thread 7228
    #0 0x00007fffb8c61f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007fffb8c62125 libc.prx+0x42125
    [rsp+0x28] 0x00007fffd1fe402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007fffd28cbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007fffd28ccad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff728ee23b5 guest_set_env_tests.exe+0x23b5
    [rsp+0x288] 0x00007ff728eeb226 guest_set_env_tests.exe+0xb226
    [rsp+0x298] 0x00007fffb8c92520 libc.prx+0x72520
    [rsp+0x2d8] 0x00007ff728ee32e0 guest_set_env_tests.exe+0x32e0
    [rsp+0x328] 0x00007ff728ee176b guest_set_env_tests.exe+0x176b
    [rsp+0x368] 0x00007ff728ee13ba guest_set_env_tests.exe+0x13ba
    [rsp+0x408] 0x00007ff728ee1080 guest_set_env_tests.exe+0x1080
    [rsp+0x448] 0x00007fffd2c54f80 KERNEL32.DLL+0x14f80
    [rsp+0x478] 0x00007fffd4adedcb ntdll.dll+0x7edcb
  all threads:
  thread 768 '': rip 0x00007fffd4b03ec4 ntdll.dll+0xa3ec4 rsp 0x000000000151fc28 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffd4a6b77f ntdll.dll+0xb77f
      0x00007fffd2c54f80 KERNEL32.DL
```
