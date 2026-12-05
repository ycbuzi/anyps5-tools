# #28973 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47413485281
head 9216509dd6 merged into main 9c50b8c43a as 558f3bf4f2; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1033s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7656; run 2: 99% tests passed, 2 tests failed out of 7656
failing on main too: none
new failures: guest_timed_wait_cpu
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4138/7656 Test #4018: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   16.87 sec
          Start 4154: agc_vertex_layer_export
4139/7656 Test #4153: agc_vertex_input_validation ...............................................................................................   Passed    0.07 sec
          Start 4155: agc_vop1_control_decode
4140/7656 Test #4154: agc_vertex_layer_export ...................................................................................................   Passed    0.03 sec
          Start 4156: agc_vop1_sdwa_move_decode
4141/7656 Test #4155: agc_vop1_control_decode ...................................................................................................   Passed    0.02 sec
          Start 4157: agc_vop2_encoding_decode
4142/7656 Test #4156: agc_vop1_sdwa_move_decode .................................................................................................   Passed    0.02 sec
          Start 4158: agc_vop3_interp_decode
4143/7656 Test #4157: agc_vop2_encoding_decode ..................................................................................................   Passed    0.02 sec
          Start 4159: agc_wave_control_decode
4144/7656 Test #4158: agc_vop3_interp_decode ....................................................................................................   Passed    0.02 sec
          Start 4160: agc_worker_affinity
4145/7656 Test #4160: agc_worker_affinity .......................................................................................................***Skipped   0.07 sec
          Start 4161: agc_worker_affinity_explicit
4146/7656 Test #4159: agc_wave_control_decode ...................................................................................................   Passed    0.08 sec
          Start 4162: agc_worker_sampler_default
4147/7656 Test #4161: agc_worker_affinity_explicit ..............................................................................................***Skipped   0.01 sec
          Start 4163: agc_worker_sampler_selected
4148/7656 Test #4152: agc_vertex_input ..........................................................................................................   Passed    0.63 sec
          Start 4164: agc_worker_sampler_unselected
4149/7656 Test #4162: agc_worker_sampler_default ................................................................................................   Passed    0.22 sec
          Start 4165: agc_worker_sampler_process
4150/7656 Test #4164: agc_worker_sampler_unselected .............................................................................................   Passed    0.21 sec
          Start 4166: agc_write_tracking
--
  21/7656 Test #4018: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start  213: conventions_git_errors
  22/7656 Test  #219: conventions_unknown_nids ..................................................................................................   Passed   10.93 sec
          Start  384: release_package
  23/7656 Test  #227: test_registration_DisabledScriptRegistrationTests .........................................................................   Passed   10.23 sec
          Start 6952: guest_raise_exception
  24/7656 Test  #886: test_executable_manifests .................................................................................................   Passed   13.53 sec
          Start  380: pr_overlap_export_cache
  25/7656 Test  #213: conventions_git_errors ....................................................................................................   Passed   10.61 sec
          Start  375: pr_overlap_branch_scan
  26/7656 Test  #384: release_package ...........................................................................................................   Passed   11.06 sec
          Start   49: import_audit
7651/7656 Test #6881: guest_timed_wait_cpu ......................................................................................................Exit code 0xc0000409***Exception:   2.98 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 580 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
sceKernelUsleep(100 us): calling-thread CPU 3.3% (limit <= 40%)
sceKernelUsleep(100 us): P99 overshoot 6167 us (limit < 2900 us), max overshoot 9124 us EXCEEDED
sceKernelUsleep(100 us): calling-thread CPU 1.6% (limit <= 40%)
sceKernelUsleep(100 us): P99 overshoot 5218 us (limit < 2900 us), max overshoot 9180 us EXCEEDED
sceKernelUsleep(100 us): calling-thread CPU 1.7% (limit <= 40%)
sceKernelUsleep(100 us): P99 overshoot 5624 us (limit < 2900 us), max overshoot 9859 us EXCEEDED
FATAL: abort() (SIGABRT) on thread 120556
    #0 0x00007ffaee472ba8 libc.prx+0x42ba8
    #1 0x00007ffaee6715d9 libc.prx+0x2415d9
    #2 0x0000000000bff950
  stack return address candidates:
    [rsp+0x8] 0x00007ffaee472dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffaee472dc0 libc.prx+0x42dc0
    [rsp+0x38] 0x00007ffb192b19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffb19294ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff67e1f6af3 guest_timed_wait_cpu_tests.exe+0x6af3
    [rsp+0x118] 0x00007ff67e1f176b guest_timed_wait_cpu_tests.exe+0x176b
    [rsp+0x128] 0x00007ff67e1f4ef8 guest_timed_wait_cpu_tests.exe+0x4ef8
    [rsp+0x158] 0x00007ff67e1f13ba guest_timed_wait_cpu_tests.exe+0x13ba
    [rsp+0x1f8] 0x00007ff67e1f1080 guest_timed_wait_cpu_tests.exe+0x1080
    [rsp+0x238] 0x00007ffb1a8cdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x268
```
