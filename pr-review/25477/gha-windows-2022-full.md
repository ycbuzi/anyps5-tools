# #25477 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46393735646
head 2b116f96be merged into main b3c7769bc5 as 4c969f4403; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1648s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 7488; run 2: 99% tests passed, 4 tests failed out of 7488
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_np_manager
failed in one of the two runs only (not counted): guest_avplayer

## failure output
```
4329/7488 Test #4310: guest_avplayer ............................................................................................................   Passed   15.98 sec
          Start 4348: guest_ces_wide_module
4330/7488 Test #4343: guest_ces_unicode .........................................................................................................   Passed   40.06 sec
          Start 4349: guest_ces_chinese
4331/7488 Test #4344: guest_ces_unicode_module ..................................................................................................   Passed   40.70 sec
          Start 4350: guest_ces_chinese_module
4332/7488 Test #4349: guest_ces_chinese .........................................................................................................   Passed    1.35 sec
          Start 4351: guest_ces_mbc
4333/7488 Test #4350: guest_ces_chinese_module ..................................................................................................   Passed    1.36 sec
          Start 4352: guest_ces_mbc_module
4334/7488 Test #4351: guest_ces_mbc .............................................................................................................   Passed   10.42 sec
          Start 4353: guest_ces_jis2004
4335/7488 Test #4347: guest_ces_wide ............................................................................................................   Passed   48.26 sec
          Start 4354: guest_ces_jis2004_module
4336/7488 Test #4353: guest_ces_jis2004 .........................................................................................................   Passed    0.36 sec
          Start 4355: guest_ces_iso646
4337/7488 Test #4352: guest_ces_mbc_module ......................................................................................................   Passed   10.36 sec
          Start 4356: guest_ces_iso646_module
4338/7488 Test #4354: guest_ces_jis2004_module ..................................................................................................   Passed    0.37 sec
          Start 4357: guest_ces_iso2022
4339/7488 Test #4355: guest_ces_iso646 ..........................................................................................................   Passed    0.88 sec
          Start 4358: guest_ces_iso2022_module
4340/7488 Test #4357: guest_ces_iso2022 .........................................................................................................   Passed    0.53 sec
          Start 4359: guest_ces_setters
4341/7488 Test #4359: guest_ces_setters .........................................................................................................   Passed    0.10 sec
          Start 4360: guest_ces_setters_module
--
  21/7488 Test #4310: guest_avplayer ............................................................................................................***Failed   10.41 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 503 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Source.cpp:221 Open] Could not open /app0/missing.mp4: No such file or directory
video fell 169 ms behind the audio

          Start  367: pr_overlap_exports
  22/7488 Test  #360: agc_test_split ............................................................................................................   Passed   15.73 sec
          Start 1157: test_thread_local_destructors
  23/7488 Test #6646: guest_sandbox_certificate_race ............................................................................................   Passed   13.07 sec
          Start 6790: guest_raise_exception
  24/7488 Test #1157: test_thread_local_destructors .............................................................................................   Passed   10.48 sec
          Start  864: title_run
5972/7488 Test #5989: guest_np_manager ..........................................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
NpManager: the value classes need an initialized user service
FATAL: abort() (SIGABRT) on thread 5428
    #0 0x00007ffaddce1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffaddce2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb0402402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb0455bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb0455cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff784a21a9a guest_np_manager_tests.exe+0x1a9a
    [rsp+0x118] 0x00007ff784a265b1 guest_np_manager_tests.exe+0x65b1
    [rsp+0x688] 0x00007ffb06914fe5 ntdll.dll+0x14fe5
    [rsp+0x6c8] 0x00007ffb06917a6a ntdll.dll+0x17a6a
    [rsp+0x7b8] 0x00007ffb0691a8c1 ntdll.dll+0x1a8c1
    [rsp+0x7e8] 0x00007ffb0691c94d ntdll.dll+0x1c94d
    [rsp+0x7f8] 0x00007ffb044f208b ucrtbase.dll+0x1208b
    [rsp+0x878] 0x00007ffb06914fe5 ntdll.dll+0x14fe5
    [rsp+0x8b8] 0x00007ffb0691ea93 ntdll.dll+0x1ea93
    [rsp+0x8d8] 0x00007ffb069209e4 ntdll.dll+0x209e4
    [rsp+0x908] 0x00007ffb0691468a ntdll.dll+0x1468a
    [rsp+0x958] 0x00007ffb0691c94d ntdll.dll+0x1c94d
    [rsp+0x9c8] 0x00007ffb069209e4 ntdll.dll+0x209e4
    [rsp+0x9f8] 0x00007ffb069616ea ntdll.dll+0x616ea
    [rsp+0xa18] 0x00007ffb0691739a ntdll.dll+0x1
```
