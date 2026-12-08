# #22178 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47967658468
head d0ff6eaf6a merged into main 559774628b as 9af37088fa; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 302s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 1242; run 2: 99% tests passed, 1 tests failed out of 1242
failing on main too: none
new failures: test_script_registration

## failure output
```
244/1242 Test  #245: test_script_registration ..................................................................................................***Failed    1.17 sec
error: tools/tests/test_configure_seed.py runs only some of its test classes; never run: SelectionTests, RenderLineTests, WriteSeedTests
1 test script(s) leave test classes unrun: name each class in an add_test, or run the whole script

          Start  248: tools_release_notes_check
 245/1242 Test  #248: tools_release_notes_check .................................................................................................   Passed    0.77 sec
          Start  249: tools_prepare_release_notes
 246/1242 Test  #249: tools_prepare_release_notes ...............................................................................................   Passed    0.68 sec
          Start  250: check_skips_ctest
 247/1242 Test  #247: build_eligibility .........................................................................................................   Passed    3.80 sec
          Start  251: pr_intake_reopen
 248/1242 Test  #251: pr_intake_reopen ..........................................................................................................   Passed    0.26 sec
          Start  252: tools_pe_inventory
 249/1242 Test  #235: conventions_debt_fragments ................................................................................................   Passed   16.55 sec
          Start  253: rebase_verify
 250/1242 Test  #252: tools_pe_inventory ........................................................................................................   Passed    1.49 sec
          Start  254: rebase_verify_shard_1
 251/1242 Test  #250: check_skips_ctest .........................................................................................................   Passed    3.67 sec
          Start  255: rebase_verify_shard_2
 252/1242 Test  #241: test_registration_DisabledScriptRegistrationTests .........................................................................   Passed   13.23 sec
          Start  256: check_test_registration_script
 253/1242 Test  #256: check_test_registration_script ............................................................................................   Passed    0.15 sec
          Start  257: check_skips
 254/1242 Test  #257: check_skips ...............................................................................................................   Passed    2.84 sec
          Start  258: check_skips_privilege
 255/1242 Test  #258: check_skips_privilege .....................................................................................................   Passed    4.07 sec
--
   1/1242 Test  #245: test_script_registration ..................................................................................................***Failed    1.26 sec
error: tools/tests/test_configure_seed.py runs only some of its test classes; never run: SelectionTests, RenderLineTests, WriteSeedTests
1 test script(s) leave test classes unrun: name each class in an add_test, or run the whole script

          Start  253: rebase_verify
   2/1242 Test   #43: progress_prs ..............................................................................................................   Passed   21.71 sec
          Start  204: performance_bisect
   3/1242 Test  #254: rebase_verify_shard_1 .....................................................................................................   Passed   22.09 sec
          Start  194: conventions_function_bodies_shard_3
   4/1242 Test  #255: rebase_verify_shard_2 .....................................................................................................   Passed   22.39 sec
          Start  924: frame_replay_compare
   5/1242 Test  #253: rebase_verify .............................................................................................................   Passed   22.12 sec
          Start  227: conventions_git_errors
```
