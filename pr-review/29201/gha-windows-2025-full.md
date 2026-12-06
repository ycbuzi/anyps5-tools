# #29201 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47583592470
head f087d5c5f1 merged into main fcf49877e7 as 3300feaa8c; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 2753s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7938; run 2: 99% tests passed, 1 tests failed out of 7938
failing on main too: none
new failures: conventions_ci_gate

## failure output
```
220/7938 Test  #217: conventions_ci_gate .......................................................................................................***Failed    3.03 sec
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
Ran 25 tests in 2.848s

FAILED (failures=1)

          Start  221: tools_configure_diff
 221/7938 Test  #221: tools_configure_diff ......................................................................................................   Passed    1.10 sec
          Start  222: ctest_no_tests_flag
 222/7938 Test  #222: ctest_no_tests_flag .......................................................................................................   Passed    0.12 sec
          Start  223: conventions_doc_links
 223/7938 Test  #220: tools_base_ref ............................................................................................................   Passed    2.83 sec
          Start  224: conventions_doc_anchors
 224/7938 Test  #224: conventions_doc_anchors ...................................................................................................   Passed    1.82 sec
--
   3/7938 Test  #217: conventions_ci_gate .......................................................................................................***Failed    2.58 sec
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
```
