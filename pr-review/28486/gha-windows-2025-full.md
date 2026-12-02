# #28486 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46793207218
head 4b3ae22843 merged into main 68d65e6b14 as 80272a6259; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 614s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7499; run 2: Reusable HTTP client body, framing, range, cache, reopen, isolation and cancellation tests passed
failing on main too: none
new failures: guest_file_vector
failed in one of the two runs only (not counted): avplayer_http_patched_modules restricted_undefined_symbols_guest_7 title_run

## failure output
```
4337/7499 Test #4328: avplayer_http_patched_modules .............................................................................................   Passed   11.89 sec
          Start 4356: guest_ces_japanese
4338/7499 Test #4356: guest_ces_japanese ........................................................................................................   Passed    0.35 sec
          Start 4357: guest_ces_japanese_module
4339/7499 Test #4357: guest_ces_japanese_module .................................................................................................   Passed    0.33 sec
          Start 4358: guest_ces_wide
4340/7499 Test #4321: guest_avplayer ............................................................................................................   Passed   15.83 sec
          Start 4359: guest_ces_wide_module
4341/7499 Test #4355: guest_ces_unicode_module ..................................................................................................   Passed   50.54 sec
          Start 4360: guest_ces_chinese
4342/7499 Test #4354: guest_ces_unicode .........................................................................................................   Passed   51.10 sec
          Start 4361: guest_ces_chinese_module
4343/7499 Test #4360: guest_ces_chinese .........................................................................................................   Passed    1.47 sec
          Start 4362: guest_ces_mbc
4344/7499 Test #4361: guest_ces_chinese_module ..................................................................................................   Passed    1.47 sec
          Start 4363: guest_ces_mbc_module
4345/7499 Test #4358: guest_ces_wide ............................................................................................................   Passed   58.93 sec
          Start 4364: guest_ces_jis2004
4346/7499 Test #4364: guest_ces_jis2004 .........................................................................................................   Passed    0.25 sec
          Start 4365: guest_ces_jis2004_module
4347/7499 Test #4365: guest_ces_jis2004_module ..................................................................................................   Passed    0.27 sec
          Start 4366: guest_ces_iso646
4348/7499 Test #4362: guest_ces_mbc .............................................................................................................   Passed   12.14 sec
          Start 4367: guest_ces_iso646_module
4349/7499 Test #4366: guest_ces_iso646 ..........................................................................................................   Passed    0.85 sec
          Start 4368: guest_ces_iso2022
--
  53/7499 Test #4328: avplayer_http_patched_modules .............................................................................................***Timeout  60.01 sec
WROTE: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-fa891e65f712e9ba/libc.exports

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-fa891e65f712e9ba/libc.prx

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-fa891e65f712e9ba/libkernel.prx

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-fa891e65f712e9ba/libkernel_sys.prx

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-fa891e65f712e9ba/libSceLibcInternal.prx

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-fa891e65f712e9ba/libSceHttp.prx

7477/7499 Test #6935: guest_file_vector .........................................................................................................***Timeout 329.08 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 545 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-1866081973200\concurrent.bin flags=0x2 nativeFlags=0x8002 mode=00
[src/Open.cpp:484 sceKernelOpen] path=anyps5-file-vector-test-1866081973200\large.bin flags=0x602 nativeFlags=0x8302 mode=0644

          Start 1993: agc_driver_flat_store
7478/7499 Test #1993: agc_driver_flat_store .....................................................................................................***Skipped   0.01 sec
          Start 2703: agc_driver_constant_store
7479/7499 Test #2703: agc_driver_constant_store .................................................................................................***Skipped   0.03 sec
          Start 2704: agc_driver_constant_store_full
7480/7499 Test #2704: agc_driver_constant_store_full ............................................................................................***Skipped   0.03 sec
          Start 2705: agc_driver_constant_store_none
7481/7499 Test #2705: agc_driver_constant_store_none ............................................................................................***Skipped   0.03 sec
          Start 2998: agc_driver_pm4_order_signal
7482/7499 Test #2998: agc_driver_pm4_order_signal ...............................................................................................   Passed    0.24 sec
          Start 3272: agc_driver_prepared_graphics_prebuild_unset
7483/7499 Test #3272: agc_driver_prepared_graphics_prebuild_unset ...............................................................................***Skipped   0.01 sec
          Start 3273: agc_driver_prepared_graphics_prebuild_0
7484/7499 Test #3273: agc_driver_prepared_graphics_prebuild_0 ...........................................
```
