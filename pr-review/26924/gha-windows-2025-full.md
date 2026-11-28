# #26924 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head bf37907c1c merged into main 21940f44a5 as 8eadaece07; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 2089s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6969; run 2: 99% tests passed, 2 tests failed out of 6969
failing on main too: none
new failures: guest_icu_utf_conversions
failed in one of the two runs only (not counted): guest_avplayer

## failure output
```
3971/6969 Test #3949: guest_avplayer ............................................................................................................   Passed   15.23 sec
          Start 3986: guest_ces_wide_module
3972/6969 Test #3980: guest_ces_dbcs_module .....................................................................................................   Passed    7.60 sec
          Start 3987: guest_ces_chinese
3973/6969 Test #3955: avplayer_http_patched_modules .............................................................................................   Passed   14.13 sec
          Start 3988: guest_ces_chinese_module
3974/6969 Test #3987: guest_ces_chinese .........................................................................................................   Passed    1.63 sec
          Start 3989: guest_ces_mbc
3975/6969 Test #3988: guest_ces_chinese_module ..................................................................................................   Passed    1.86 sec
          Start 3990: guest_ces_mbc_module
3976/6969 Test #3989: guest_ces_mbc .............................................................................................................   Passed   15.94 sec
          Start 3991: guest_ces_jis2004
3977/6969 Test #3991: guest_ces_jis2004 .........................................................................................................   Passed    0.31 sec
          Start 3992: guest_ces_jis2004_module
3978/6969 Test #3992: guest_ces_jis2004_module ..................................................................................................   Passed    0.32 sec
          Start 3993: guest_ces_iso646
3979/6969 Test #3990: guest_ces_mbc_module ......................................................................................................   Passed   15.78 sec
          Start 3994: guest_ces_iso646_module
3980/6969 Test #3993: guest_ces_iso646 ..........................................................................................................   Passed    1.12 sec
          Start 3995: guest_ces_iso2022
3981/6969 Test #3994: guest_ces_iso646_module ...................................................................................................   Passed    1.09 sec
          Start 3996: guest_ces_iso2022_module
3982/6969 Test #3995: guest_ces_iso2022 .........................................................................................................   Passed    0.57 sec
          Start 3997: guest_ces_setters
3983/6969 Test #3997: guest_ces_setters .........................................................................................................   Passed    0.04 sec
          Start 3998: guest_ces_setters_module
--
  29/6969 Test #3949: guest_avplayer ............................................................................................................***Failed   11.09 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 542 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Source.cpp:218 Open] Could not open /app0/missing.mp4: No such file or directory
video fell 155 ms behind the audio

          Start  374: release_package
  30/6969 Test  #845: title_run .................................................................................................................   Passed   19.97 sec
          Start 3955: avplayer_http_patched_modules
  31/6969 Test  #372: pr_overlap_names ..........................................................................................................   Passed   20.01 sec
          Start  365: pr_overlap_branch_scan
  32/6969 Test  #264: select_tests_SelectArgumentTests ..........................................................................................   Passed   20.02 sec
          Start  370: pr_overlap_export_cache
4291/6969 Test #4302: guest_icu_utf_conversions .................................................................................................***Timeout  10.02 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 526 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4307: guest_icu_utf32
4292/6969 Test #4307: guest_icu_utf32 ...........................................................................................................   Passed    0.07 sec
          Start 4308: guest_icu_java_utf8
4293/6969 Test #4308: guest_icu_java_utf8 .......................................................................................................   Passed    0.72 sec
          Start 4309: guest_icu_compare
4294/6969 Test #4309: guest_icu_compare .........................................................................................................   Passed    0.05 sec
          Start 4310: guest_icu_search
4295/6969 Test #4310: guest_icu_search ..........................................................................................................   Passed    0.05 sec
          Start 4311: guest_icu_character
4296/6969 Test #4311: guest_icu_character .......................................................................................................   Passed    0.05 sec
          Start 4312: guest_icu_time_zone_cache
4297/6969 Test #4312: guest_icu_time_zone_cache .................................................................................................  
```
