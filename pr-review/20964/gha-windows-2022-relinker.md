# #20964 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46994492847
head 23c220cb3e merged into main b396d834cb as eb67ad3e2e; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 20s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 1172; run 2: 99% tests passed, 1 tests failed out of 1172
failing on main too: none
new failures: pr_overlap_progress

## failure output
```
374/1172 Test  #377: pr_overlap_progress .......................................................................................................***Failed    0.65 sec
.F.F...F....
======================================================================
FAIL: test_fetch_compares_the_new_head_of_a_pull_request_pushed_during_the_run (__main__.ProgressTests.test_fetch_compares_the_new_head_of_a_pull_request_pushed_during_the_run)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_pr_overlap_progress.py", line 79, in test_fetch_compares_the_new_head_of_a_pull_request_pushed_during_the_run
    self.assertEqual(lines, [
    ~~~~~~~~~~~~~~~~^^^^^^^^^
        f"pr_overlap: pull request #2 moved from {f'{2:040x}'[:10]} to {moved[:10]} during this run; comparing {moved[:10]}",
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        "pr_overlap: fetched 3/3 pull request heads",
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    ])
    ^^
AssertionError: Lists differ: ['pr_[83 chars]ring eeeeeeeeee', 'pr_overlap: fetched 4/4 missing commits'] != ['pr_[83 chars]ring eeeeeeeeee', 'pr_overlap: fetched 3/3 pull request heads']

First differing element 1:
'pr_overlap: fetched 4/4 missing commits'
'pr_overlap: fetched 3/3 pull request heads'

  ['pr_overlap: pull request #2 moved from 0000000000 to eeeeeeeeee during this '
   'run; comparing eeeeeeeeee',
-  'pr_overlap: fetched 4/4 missing commits']
+  'pr_overlap: fetched 3/3 pull request heads']

--
   1/1172 Test  #377: pr_overlap_progress .......................................................................................................***Failed    0.69 sec
.F.F...F....
======================================================================
FAIL: test_fetch_compares_the_new_head_of_a_pull_request_pushed_during_the_run (__main__.ProgressTests.test_fetch_compares_the_new_head_of_a_pull_request_pushed_during_the_run)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_pr_overlap_progress.py", line 79, in test_fetch_compares_the_new_head_of_a_pull_request_pushed_during_the_run
    self.assertEqual(lines, [
    ~~~~~~~~~~~~~~~~^^^^^^^^^
        f"pr_overlap: pull request #2 moved from {f'{2:040x}'[:10]} to {moved[:10]} during this run; comparing {moved[:10]}",
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
        "pr_overlap: fetched 3/3 pull request heads",
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```
