# #17558 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46697286130
head 723ad905a2 merged into main 1891347284 as c55cd3f222; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 577s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 7501; run 2: 99% tests passed, 3 tests failed out of 7501
failing on main too: agc_pipeline_cache_mapped_stress
new failures: conventions_git_errors tool_script_modes

## failure output
```
4072/7501 Test #3940: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   18.54 sec
          Start 4088: agc_write_tracking
4073/7501 Test #4086: agc_worker_sampler_unselected .............................................................................................   Passed    0.21 sec
          Start 4089: agc_write_tracking_generation_wrap
4074/7501 Test #4087: agc_worker_sampler_process ................................................................................................   Passed    0.23 sec
          Start 4090: agc_write_tracking_mark_order
4075/7501 Test #4089: agc_write_tracking_generation_wrap ........................................................................................   Passed    0.06 sec
          Start 4091: agc_write_tracking_metadata_commit
4076/7501 Test #4090: agc_write_tracking_mark_order .............................................................................................   Passed    0.04 sec
          Start 4092: agc_write_tracking_cpu_write_pin
4077/7501 Test #4091: agc_write_tracking_metadata_commit ........................................................................................   Passed    0.03 sec
          Start 4093: agc_resident_direct_remap
4078/7501 Test #4092: agc_write_tracking_cpu_write_pin ..........................................................................................   Passed    0.04 sec
          Start 4094: agc_rewatched_direct_shared
4079/7501 Test #4093: agc_resident_direct_remap .................................................................................................   Passed    0.03 sec
          Start 4095: agc_import_alias_shared
4080/7501 Test #4094: agc_rewatched_direct_shared ...............................................................................................   Passed    0.03 sec
          Start 4096: agc_compared_shared_generations
4081/7501 Test #4095: agc_import_alias_shared ...................................................................................................   Passed    0.03 sec
          Start 4097: agc_write_tracking_rewatch_import_pages
4082/7501 Test #4096: agc_compared_shared_generations ...........................................................................................   Passed    0.03 sec
          Start 4098: agc_write_tracking_fresh_view
4083/7501 Test #4097: agc_write_tracking_rewatch_import_pages ...................................................................................   Passed    0.03 sec
          Start 4099: agc_write_tracking_own_store_images
4084/7501 Test #4088: agc_write_tracking ........................................................................................................   Passed    0.26 sec
          Start 4100: agc_write_tracking_host_region_index
--
  21/7501 Test #3940: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.01 sec

          Start 4322: guest_avplayer
  22/7501 Test  #360: agc_test_split ............................................................................................................   Passed   15.91 sec
          Start  382: pr_overlap_names
  23/7501 Test  #879: test_executable_manifests .................................................................................................   Passed   12.39 sec
          Start   49: import_audit
  24/7501 Test  #221: conventions_debt_fragments ................................................................................................   Passed   14.89 sec
          Start  385: release_package
  25/7501 Test #4322: guest_avplayer ............................................................................................................   Passed   15.77 sec
          Start  380: pr_overlap_export_cache
  26/7501 Test  #382: pr_overlap_names ..........................................................................................................   Passed   13.44 sec
          Start  865: title_run
 223/7501 Test  #213: conventions_git_errors ....................................................................................................***Failed   12.22 sec
....F.
======================================================================
FAIL: test_top_level_python_shebangs_are_executable (__main__.ToolScriptModeTests.test_top_level_python_shebangs_are_executable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_check_conventions_git.py", line 180, in test_top_level_python_shebangs_are_executable
    self.assertEqual(mode, "100755", relative)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: '100644' != '100755'
- 100644
+ 100755
 : tools/debug_nids.py

----------------------------------------------------------------------
Ran 6 tests in 12.063s

FAILED (failures=1)

          Start  224: test_registration
 224/7501 Test  #223: conventions_helpers .......................................................................................................   Passed    0.20 sec
          Start  225: test_registration_RegistrationJsonTests
 225/7501 Test  #224: test_registration .........................................................................................................   Passed    1.02 sec
          Start  226: test_registration_ScriptRegistrationTests
 226/7501 Test  #225: test_registration_RegistrationJsonTests ...................................................................................   Passed    4.65 sec
          Start  227: test_registration_DisabledScriptRegistrationTests
--
   4/7501 Test  #213: conventions_git_errors ....................................................................................................***Failed   12.35 sec
....F.
======================================================================
FAIL: test_top_leve
```
