# #29123 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47495801094
head 0567f717d6 merged into main ceaf7b3e93 as b20273a624; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1449s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7754; run 2: 99% tests passed, 2 tests failed out of 7754
failing on main too: none
new failures: agc_pipeline_journal_extended_paths agc_pipeline_journal_long_paths

## failure output
```
3067/7754 Test #3047: agc_pipeline_journal_extended_paths .......................................................................................***Timeout  30.01 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 519 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[shader-disk-cache] \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63 (source version d629efa75ca58b63, format 100)
[pipeline-journal] loaded 2 pipelines and 3 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 2 pipelines and 4 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 4 pipelines and 5 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 4 pipelines and 5 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 5 pipelines and 6 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 5 pipelines and 6 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1735251739\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over

          Start 3073: agc_driver_pm4_ring_report
3068/7754 Test #3069: agc_driver_pm4_ring_dump_record ...........................................................................................   Passed    0.11 sec
          Start 3074: agc_driver_pm4_stall_watchdog
3069/7754 Test #3071: agc_driver_pm4_ring_disabled ..............................................................................................   Passed    0.09 sec
          Start 3075: agc_driver_pm4_stall_watchdog_invalid
3070/7754 Test #3072: agc_driver_pm4_ring_invalid ...............................................................................................   Passed    0.08 sec
          Start 3076: agc_driver_pm4_stall_watchdog_rewind
3071/7754 Test #3073: agc_driver_pm4_ring_report ................................................................................................   Passed    0.09 sec
          Start 3077: agc_driver_pm4_stall_watchdog_order
3072/7754 Test #3075: agc_driver_pm4_stall_watchdog_invalid ........
```
