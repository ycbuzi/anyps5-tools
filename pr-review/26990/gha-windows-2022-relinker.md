# #26990 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45539642351
head b3c149b6f2 merged into main 21940f44a5 as 35e1b2c93a; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 0 in 18s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 1144; run 2: 99% tests passed, 1 tests failed out of 1144
failing on main too: none
new failures: test_script_registration

## failure output
```
222/1144 Test  #225: test_script_registration ..................................................................................................***Failed    0.68 sec
error: tools/tests/test_verify_release_assets.py is a test script that no add_test or workflow runs
1 test script(s) would never run: register each with add_test, or run it from a workflow

          Start  226: tools_sanitizer_json
 223/1144 Test  #226: tools_sanitizer_json ......................................................................................................   Passed    0.48 sec
          Start  227: build_eligibility
 224/1144 Test  #218: conventions_unknown_nids ..................................................................................................   Passed   14.64 sec
          Start  228: tools_release_notes_check
 225/1144 Test  #228: tools_release_notes_check .................................................................................................   Passed    0.65 sec
          Start  229: tools_prepare_release_notes
 226/1144 Test  #229: tools_prepare_release_notes ...............................................................................................   Passed    1.45 sec
          Start  230: check_skips_ctest
 227/1144 Test  #230: check_skips_ctest .........................................................................................................   Passed    3.06 sec
          Start  231: pr_intake_reopen
 228/1144 Test  #231: pr_intake_reopen ..........................................................................................................   Passed    0.27 sec
          Start  232: tools_pe_inventory
 229/1144 Test  #227: build_eligibility .........................................................................................................   Passed    9.91 sec
          Start  233: rebase_verify
 230/1144 Test  #232: tools_pe_inventory ........................................................................................................   Passed    0.87 sec
          Start  234: rebase_verify_shard_1
 231/1144 Test  #220: conventions_debt_fragments ................................................................................................   Passed   20.14 sec
          Start  235: rebase_verify_shard_2
 232/1144 Test  #223: test_registration .........................................................................................................   Passed   25.83 sec
          Start  236: check_test_registration_script
 233/1144 Test  #236: check_test_registration_script ............................................................................................   Passed    0.13 sec
--
   1/1144 Test  #225: test_script_registration ..................................................................................................***Failed    0.78 sec
error: tools/tests/test_verify_release_assets.py is a test script that no add_test or workflow runs
1 test script(s) would never run: register each with add_test, or run it from a workflow

          Start  233: rebase_verify
   2/1144 Test   #35: progress_prs ..............................................................................................................   Passed   17.34 sec
          Start  220: conventions_debt_fragments
   3/1144 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   20.84 sec
          Start  234: rebase_verify_shard_1
   4/1144 Test  #233: rebase_verify .............................................................................................................   Passed   20.78 sec
          Start  187: conventions_function_bodies_shard_11
   5/1144 Test  #223: test_registration .........................................................................................................   Passed   21.70 sec
          Start  350: agc_test_split
```
