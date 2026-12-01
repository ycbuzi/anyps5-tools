# #9773 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46540284995
head f934c4b2c5 merged into main 93d64f2d1e as 8e534a30e0; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 783s, failed targets 0; run 1: 99% tests passed, 65 tests failed out of 7493; run 2: 99% tests passed, 66 tests failed out of 7493
failing on main too: agc_pipeline_cache_mapped_stress
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9

## failure output
```
4003/7493 Test #3933: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   12.53 sec
          Start 4015: agc_shader_frontend_pair_off
4004/7493 Test #4013: agc_shader_quad_mask_no_demote ............................................................................................   Passed    0.03 sec
          Start 4016: agc_shader_result_memo_budget
4005/7493 Test #4014: agc_shader_spanned_shuffle_memory .........................................................................................   Passed    0.02 sec
          Start 4017: agc_shader_result_memo_budget_threads
4006/7493 Test #4016: agc_shader_result_memo_budget .............................................................................................   Passed    0.02 sec
          Start 4018: agc_shader_result_memo_budget_masked
4007/7493 Test #4015: agc_shader_frontend_pair_off ..............................................................................................   Passed    0.03 sec
          Start 4019: agc_shader_result_memo_ways
4008/7493 Test #4017: agc_shader_result_memo_budget_threads .....................................................................................   Passed    0.02 sec
          Start 4020: agc_shader_result_memo_ways_masked
4009/7493 Test #4018: agc_shader_result_memo_budget_masked ......................................................................................   Passed    0.02 sec
          Start 4021: agc_shader_layout_pair
4010/7493 Test #4019: agc_shader_result_memo_ways ...............................................................................................   Passed    0.02 sec
          Start 4022: agc_shader_layout_pair_off
4011/7493 Test #4020: agc_shader_result_memo_ways_masked ........................................................................................   Passed    0.03 sec
          Start 4023: agc_shader_entry_lane_proof_budget
4012/7493 Test #4023: agc_shader_entry_lane_proof_budget ........................................................................................   Passed    0.02 sec
          Start 4024: agc_shader_memory
4013/7493 Test #4021: agc_shader_layout_pair ....................................................................................................   Passed    0.05 sec
          Start 4025: agc_shader_memory_coherent_atomic_loads
4014/7493 Test #4022: agc_shader_layout_pair_off ................................................................................................   Passed    0.05 sec
          Start 4026: agc_shader_specialized_bda_abi_none
4015/7493 Test #4026: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.02 sec
          Start 4027: agc_shader_layer_specialization_release
--
  84/7493 Test #3933: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.78 sec

          Start  379: pr_overlap_merge_bases
  85/7493 Test  #367: pr_overlap_exports ........................................................................................................   Passed   12.42 sec
          Start  878: test_executable_manifests
  86/7493 Test  #221: conventions_debt_fragments ................................................................................................   Passed   13.91 sec
          Start  864: title_run
  87/7493 Test  #188: conventions_function_bodies_shard_11 ......................................................................................   Passed   11.71 sec
          Start  300: vulkan_validation_gate_commands
  88/7493 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed   10.43 sec
          Start  213: conventions_git_errors
  89/7493 Test  #864: title_run .................................................................................................................   Passed   10.37 sec
          Start 3242: agc_driver_pipeline_profile
   1/7493 Test  #970: public_headers ............................................................................................................***Failed    4.98 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 431, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 420, in main
    umbrellas, headers, count = audit()
                                ~~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 341, in audit
    raise RuntimeError("\n".join(errors))
RuntimeError: _ZNSt20bad_array_new_lengthD0Ev_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\libc\include\Api.hpp:1751, core\libs\tests\GuestStandardExceptionClasses.cpp:29
_ZSt26__throw_bad_variant_accessv_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\libc\include\Api.hpp:1938, core\libs\tests\GuestStandardExceptionClasses.cpp:141
_ZSt19_Throw_bad_weak_ptrv_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\libc\include\Api.hpp:1937, core\libs\tests\GuestStandardExceptionClasses.cpp:139
_ZNSt9bad_allocD2Ev_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\libc\include\Api.hpp:1744, core\libs\tests\GuestStandardExceptionClasses.cpp:25
__cxa_throw_bad_array_new_length_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\libc\include\Api.hpp:1916, core\libs\tests\GuestStandardExceptionClasses.cpp:144
_ZNSt13runtime_errorD0Ev_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\libc\include\Api.hpp:1786, core\libs\tests\GuestStandardExceptionClasses.cpp:83
_ZNSt17bad_function_callD1Ev_nid_postfix: expected exactly one header declaration; found 2: core\libs\prx\li
```
