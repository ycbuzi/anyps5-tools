# #26907 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head 372850a14e merged into main 21940f44a5 as 70ea4b86e7; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 2054s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6969; run 2: 99% tests passed, 1 tests failed out of 6969
failing on main too: none
new failures: guest_icu_utf_conversions

## failure output
```
4291/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.03 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 539 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4307: guest_icu_utf32
4292/6969 Test #4307: guest_icu_utf32 ...........................................................................................................   Passed    0.05 sec
          Start 4308: guest_icu_java_utf8
4293/6969 Test #4308: guest_icu_java_utf8 .......................................................................................................   Passed    0.72 sec
          Start 4309: guest_icu_compare
4294/6969 Test #4309: guest_icu_compare .........................................................................................................   Passed    0.05 sec
          Start 4310: guest_icu_search
4295/6969 Test #4310: guest_icu_search ..........................................................................................................   Passed    0.07 sec
          Start 4311: guest_icu_character
4296/6969 Test #4311: guest_icu_character .......................................................................................................   Passed    0.05 sec
          Start 4312: guest_icu_time_zone_cache
4297/6969 Test #4312: guest_icu_time_zone_cache .................................................................................................   Passed    0.05 sec
          Start 4313: guest_icu_configuration
4298/6969 Test #4313: guest_icu_configuration ...................................................................................................   Passed    0.06 sec
          Start 4314: guest_icu_properties
4299/6969 Test #4314: guest_icu_properties ......................................................................................................   Passed    0.05 sec
          Start 4315: guest_icu_code_point_trie
4300/6969 Test #4306: guest_icu_comparisons .....................................................................................................   Passed    9.67 sec
          Start 4316: guest_icu_null_locale_turkish
4301/6969 Test #4316: guest_icu_null_locale_turkish .............................................................................................   Passed    0.08 sec
          Start 4317: guest_icu_null_locale_arabic
4302/6969 Test #4317: guest_icu_null_locale_arabic ..............................................................................................   Passed    0.04 sec
--
   3/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 554 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start  223: test_registration
   4/6969 Test #2732: agc_graphics_profile_draw .................................................................................................   Passed   44.53 sec
          Start  233: rebase_verify
   5/6969 Test  #223: test_registration .........................................................................................................   Passed   47.18 sec
          Start 2743: agc_driver_graphics
   6/6969 Test  #233: rebase_verify .............................................................................................................   Passed   44.44 sec
          Start  235: rebase_verify_shard_2
   7/6969 Test #3985: guest_ces_wide ............................................................................................................   Passed   96.24 sec
          Start  234: rebase_verify_shard_1
```
