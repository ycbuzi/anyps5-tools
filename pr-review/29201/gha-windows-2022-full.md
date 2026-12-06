# #29201 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47583592470
head f087d5c5f1 merged into main fcf49877e7 as 40b23d743e; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 3603s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7938; run 2: 99% tests passed, 3 tests failed out of 7938
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: conventions_ci_gate
failed in one of the two runs only (not counted): guest_cpu_time_clocks guest_kernel_sys_ksem

## failure output
```
220/7938 Test  #217: conventions_ci_gate .......................................................................................................***Failed    3.52 sec
.................F.......
======================================================================
FAIL: test_repository_workflows_pass (__main__.CiGateTests.test_repository_workflows_pass)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_check_conventions_ci_gate.py", line 216, in test_repository_workflows_pass
    self.assertNotIn("ci-gate", result.stdout, result.stdout + result.stderr)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 'ci-gate' unexpectedly found in '.github/workflows/lockfile.yml:14: error: [ci-gate] A job that runs for pull requests needs a file filter: paths on the pull_request trigger, or needs eligibility and an if on its outputs: lockfile\n1 findings, 1 errors; GitHub shows at most 10 error annotations, the job summary lists all\n' : .github/workflows/lockfile.yml:14: error: [ci-gate] A job that runs for pull requests needs a file filter: paths on the pull_request trigger, or needs eligibility and an if on its outputs: lockfile
1 findings, 1 errors; GitHub shows at most 10 error annotations, the job summary lists all


----------------------------------------------------------------------
Ran 25 tests in 3.273s

FAILED (failures=1)

          Start  221: tools_configure_diff
 221/7938 Test  #220: tools_base_ref ............................................................................................................   Passed    2.87 sec
          Start  222: ctest_no_tests_flag
 222/7938 Test  #222: ctest_no_tests_flag .......................................................................................................   Passed    0.14 sec
          Start  223: conventions_doc_links
 223/7938 Test  #221: tools_configure_diff ......................................................................................................   Passed    1.49 sec
          Start  224: conventions_doc_anchors
 224/7938 Test  #224: conventions_doc_anchors ...................................................................................................   Passed    2.29 sec
--
   6/7938 Test  #217: conventions_ci_gate .......................................................................................................***Failed    2.73 sec
.................F.......
======================================================================
FAIL: test_repository_workflows_pass (__main__.CiGateTests.test_repository_workflows_pass)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_check_conventions_ci_gate.py", line 216, in test_repository_workflows_pass
    self.assertNotIn("ci-gate", result.stdout, result.stdout + result.stderr)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 'ci-gate' unexpectedly found in '.github/workflows/lockfile.yml:14: error: [ci-gate] A job that runs for pull requests needs a file filter: paths on the pull_request trigger, or needs eligibility and an if on its outputs: lockfile\n1 findings, 1 errors; GitHub shows at most 10 error annotations, the job summary lists all\n' : .github/workflows/lockfile.yml:14: error: [ci-gate] A job that runs for pull requests needs a file filter: paths on the pull_request trigger, or needs eligibility and an if on its outputs: lockfile
1 findings, 1 errors; GitHub shows at most 10 error annotations, the job summary lists all


7120/7938 Test #7141: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.43 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1142 RunThread] RunThread entry=0x7ff7f2bf18e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 6220
    #0 0x00007ff8a4142c68 libc.prx+0x42c68
  stack return address candidates:
    [rsp+0x8] 0x00007ff8a4142e95 libc.prx+0x42e95
    [rsp+0x28] 0x00007ff8c328402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff8c2ffbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff8c2ffcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7f2bf38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff8c59f2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7f2bf176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7f2bf1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7f2bf13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7f2bf1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff8c3da4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff8c5a1edcb ntdll.dll+0x7edcb
  all threads:
  thread 4304 '': rip 0x00007ff8c5a43ec4 ntdll.dll+0xa3ec4 rsp 0x000000000184f9e8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff8c59ab77f ntdll.dll+0xb77f
      0x00007ff8c3da4f80 KERNEL32.DLL+0x14f80
      0x00007ff8c5a1edcb ntdll.dll+0x7edcb
  thread 6916 '': rip 0x00007ff8c5a43ec4 ntdll.dll+0xa3ec4 rsp 0x0000000001a4f478 rbp 0x0000000000000000
--
   3/7938 Test #7141: guest_cpu_time_clocks .....................................................................................................   Passed    0.95 sec
          Start 4376: agc_shader_replay_requests
   4/7938 Test #3573: agc_driver_pm4_replay .............................
```
