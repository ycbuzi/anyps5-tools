# #29123 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47495801094
head 0567f717d6 merged into main ceaf7b3e93 as b20273a624; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1346s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 7754; run 2: 99% tests passed, 4 tests failed out of 7754
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_pipeline_journal_extended_paths agc_pipeline_journal_long_paths

## failure output
```
3057/7754 Test #3047: agc_pipeline_journal_extended_paths .......................................................................................***Timeout  30.11 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[shader-disk-cache] \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63 (source version d629efa75ca58b63, format 100)
[pipeline-journal] loaded 2 pipelines and 3 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 2 pipelines and 4 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 4 pipelines and 5 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 4 pipelines and 5 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 5 pipelines and 6 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 5 pipelines and 6 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over
[pipeline-journal] loaded 0 pipelines and 0 modules (0.0 MiB) from \\?\C:\Users\RUNNER~1\AppData\Local\Temp\aps5-pipeline-journal-mock-2333576640\cache-ä漢\dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd\d629efa75ca58b63\pipelines.journal in 0 ms; written by another build or device, starting over

          Start 3063: agc_driver_fault_only_template_records
3058/7754 Test #3062: agc_driver_misaligned_shader_data_moves_unrecorded ........................................................................   Passed    0.12 sec
          Start 3064: agc_driver_fault_only_template_records_kept
3059/7754 Test #3063: agc_driver_fault_only_template_records ....................................................................................   Passed    0.19 sec
          Start 3065: agc_driver_fault_only_template_records_loop_guard
3060/7754 Test #3064: agc_driver_fault_only_template_records_kept ...............................................................................   Passed    0.19 sec
          Start 3066: agc_driver_fault_only_template_records_loop_guard_kept
3061/7754 Test #3065: agc_driver_fault_only_template_records_loop_guard .........................................................................   Passed    0.17 sec
          Start 3067: agc_driver_pm4_failure
3062/7754 Test #3066: agc_drive
```
