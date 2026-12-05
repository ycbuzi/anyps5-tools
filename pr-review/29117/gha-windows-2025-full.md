# #29117 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47495801094
head 8fb53c1e7c merged into main ceaf7b3e93 as d7a07d1da6; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1078s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7706; run 2: 99% tests passed, 2 tests failed out of 7706
failing on main too: none
new failures: agc_pipeline_journal_extended_paths agc_pipeline_journal_long_paths

## failure output
```
3053/7706 Test #3028: agc_pipeline_journal_extended_paths .......................................................................................***Timeout  30.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 524 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[shader-disk-cache] \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff (source version 374dbc93c48a63ff, format 100)
[pipeline-journal] loaded 2 pipelines and 3 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms
[pipeline-journal] loaded 2 pipelines and 4 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms
[pipeline-journal] loaded 4 pipelines and 5 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms
[pipeline-journal] loaded 4 pipelines and 5 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms
[pipeline-journal] loaded 5 pipelines and 6 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms
[pipeline-journal] loaded 5 pipelines and 6 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-1088119603\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\374dbc93c48a63ff\pipelines.journal in 0 ms; written by another build or device, starting over

          Start 3059: agc_driver_pm4_stall_clock
3054/7706 Test #3059: agc_driver_pm4_stall_clock ................................................................................................   Passed    0.03 sec
          Start 3060: agc_driver_pm4_stall_stale
3055/7706 Test #3060: agc_driver_pm4_stall_stale ................................................................................................   Passed    0.07 sec
          Start 3061: agc_driver_pm4_ring_words
3056/7706 Test #3061: agc_driver_pm4_ring_words .................................................................................................   Passed    0.08 sec
          Start 3062: agc_driver_pm4_ring_words_invalid
3057/7706 Test #3062: agc_driver_pm4_ring_words_invalid .........................................................................................   Passed    0.07 sec
          Start 3063: agc_driver_pm4_ring_oversized
3058/7706 Test #3063: agc_driver_pm4_ring_oversized ........................................
```
