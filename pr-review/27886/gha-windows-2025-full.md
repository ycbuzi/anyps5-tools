# #27886 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46254108751
head 8f4ad97f11 merged into main 55106ef002 as 4446a3c586; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 1041s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7444; run 2: 99% tests passed, 2 tests failed out of 7444
failing on main too: none
new failures: guest_libressl_ssl_io_data
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
6093/7444 Test #5271: guest_libressl_ssl_io_data ................................................................................................***Timeout  30.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 525 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 6114: guest_savedata_backup_recovery_failure
6094/7444 Test #6113: guest_savedata_backup_recovery_recovery ...................................................................................   Passed    0.34 sec
          Start 6115: guest_savedata_backup_recovery_retry
6095/7444 Test #6112: guest_savedata_backup_recovery_replacement ................................................................................   Passed    0.77 sec
          Start 6116: guest_savedata_backup_recovery_restore
6096/7444 Test #6115: guest_savedata_backup_recovery_retry ......................................................................................   Passed    0.44 sec
          Start 6117: guest_savedata_backup_recovery_delete
6097/7444 Test #6116: guest_savedata_backup_recovery_restore ....................................................................................   Passed    0.45 sec
          Start 6118: guest_savedata_backup_recovery_invalid
6098/7444 Test #5996: guest_pad .................................................................................................................   Passed    5.42 sec
          Start 6119: guest_savedata_backup_recovery_published
6099/7444 Test #6118: guest_savedata_backup_recovery_invalid ....................................................................................   Passed    0.60 sec
          Start 6120: guest_savedata_backup_recovery_unpublished
6100/7444 Test #6119: guest_savedata_backup_recovery_published ..................................................................................   Passed    1.58 sec
          Start 6121: guest_savedata_backup_recovery_rollback
6101/7444 Test #6114: guest_savedata_backup_recovery_failure ....................................................................................   Passed    2.88 sec
6102/7444 Test #6120: guest_savedata_backup_recovery_unpublished ................................................................................   Passed    1.30 sec
          Start 6122: guest_savedata_backup_recovery_delete_sidecar_failure
          Start 6123: guest_savedata_backup_recovery_obstructed_backup
6103/7444 Test #6122: guest_savedata_backup_recovery_delete_sidecar_failure .....................................................................   Passed    0.47 sec
          Start 6124: guest_savedata_backup_recovery_obstructed_restore
6104/7444 Test #6121: guest_savedata_backup_recovery_rollback ...................................................................................   Passed    1.20 sec
--
   3/7444 Test #5271: guest_libressl_ssl_io_data ................................................................................................***Timeout  30.00 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 530 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 4314: guest_ces_unicode_module
   4/7444 Test #6880: guest_file_vector .........................................................................................................   Passed   42.69 sec
          Start 4313: guest_ces_unicode
   5/7444 Test #4318: guest_ces_wide_module .....................................................................................................   Passed   46.11 sec
          Start 6710: guest_pthread_mutex_contention
   6/7444 Test #4317: guest_ces_wide ............................................................................................................   Passed   46.04 sec
          Start 2906: agc_graphics_profile_draw
   7/7444 Test #6710: guest_pthread_mutex_contention ............................................................................................   Passed   29.32 sec
          Start 2917: agc_driver_graphics
7059/7444 Test #7020: guest_webrtc_thread .......................................................................................................   Passed    1.57 sec
          Start 7094: guest_webrtc_i420_buffer
7060/7444 Test #7092: guest_webrtc_network_manager ..............................................................................................   Passed    0.03 sec
          Start 7095: guest_webrtc_wav_reader
7061/7444 Test #7093: guest_webrtc_platform_thread ..............................................................................................   Passed    0.03 sec
          Start 7096: guest_webrtc_i420_buffer_create_create
7062/7444 Test #7094: guest_webrtc_i420_buffer ..................................................................................................   Passed    0.03 sec
          Start 7097: guest_webrtc_i420_buffer_create_virtuals
7063/7444 Test #7095: guest_webrtc_wav_reader ...................................................................................................   Passed    0.04 sec
          Start 7098: guest_webrtc_i420_buffer_create_invalid
7064/7444 Test #7096: guest_webrtc_i420_buffer_create_create ....................................................................................   Passed    0.03 sec
          Start 7099: guest_webrtc
```
