# #28915 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47389518847
head a3d9d02ff6 merged into main 82a605ad2c as c0690661c3; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 517s, failed targets 0; run 1: 99% tests passed, 67 tests failed out of 7630; run 2: 99% tests passed, 68 tests failed out of 7630
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
4093/7630 Test #4012: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   13.81 sec
          Start 4105: agc_shader_specialized_bda_abi_none
4094/7630 Test #4105: agc_shader_specialized_bda_abi_none .......................................................................................   Passed    0.06 sec
          Start 4106: agc_shader_layer_specialization_release
4095/7630 Test #4106: agc_shader_layer_specialization_release ...................................................................................   Passed    0.12 sec
          Start 4107: agc_shader_layer_specialization_kept
4096/7630 Test #4107: agc_shader_layer_specialization_kept ......................................................................................   Passed    0.06 sec
          Start 4108: agc_shader_specialized_module_release
4097/7630 Test #4108: agc_shader_specialized_module_release .....................................................................................   Passed    0.12 sec
          Start 4109: agc_shader_specialized_module_kept
4098/7630 Test #4109: agc_shader_specialized_module_kept ........................................................................................   Passed    0.03 sec
          Start 4110: agc_shader_mode_register
4099/7630 Test #4104: agc_shader_memory_coherent_atomic_loads ...................................................................................   Passed    0.78 sec
          Start 4112: agc_shader_replay_tool
4100/7630 Test #4103: agc_shader_memory .........................................................................................................   Passed    0.82 sec
          Start 4113: agc_shared_write
4101/7630 Test #4113: agc_shared_write ..........................................................................................................   Passed    0.17 sec
          Start 4114: agc_shared_write_partial_collect
4102/7630 Test #4114: agc_shared_write_partial_collect ..........................................................................................   Passed    0.08 sec
          Start 4115: agc_shared_write_partial_collect_two_pass
4103/7630 Test #4112: agc_shader_replay_tool ....................................................................................................   Passed    0.32 sec
          Start 4116: agc_snapshot_copy_failure
4104/7630 Test #4116: agc_snapshot_copy_failure .................................................................................................   Passed    0.01 sec
          Start 4117: agc_spirv_branch_targets
4105/7630 Test #4115: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.08 sec
          Start 4121: agc_spirv_failure_text
--
  89/7630 Test #4012: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.02 sec

          Start  379: pr_overlap_merge_bases
  90/7630 Test  #367: pr_overlap_exports ........................................................................................................   Passed   11.68 sec
          Start  300: vulkan_validation_gate_commands
  91/7630 Test  #239: rebase_verify .............................................................................................................   Passed   12.43 sec
          Start 3999: agc_pipeline_cache_allocation_worker
  92/7630 Test  #379: pr_overlap_merge_bases ....................................................................................................   Passed    8.56 sec
          Start  871: title_run
  93/7630 Test  #885: test_executable_manifests .................................................................................................   Passed   11.03 sec
          Start 6457: guest_usb_storage
  94/7630 Test  #300: vulkan_validation_gate_commands ...........................................................................................   Passed    9.96 sec
          Start  382: pr_overlap_names
   1/7630 Test  #977: public_headers ............................................................................................................***Failed    4.87 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 431, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 420, in main
    umbrellas, headers, count = audit()
                                ~~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 341, in audit
    raise RuntimeError("\n".join(errors))
RuntimeError: _ZN6icu_6813UnicodeFilter16getStaticClassIDEv_nid_postfix: core\libs\prx\libSceIcu\include\RttiClassIds.hpp is not included by D:\a\AnyPS5\AnyPS5\core\libs\prx\libSceIcu library umbrella
_ZN6icu_6813UnicodeString16getStaticClassIDEv_nid_postfix: core\libs\prx\libSceIcu\include\RttiClassIds.hpp is not included by D:\a\AnyPS5\AnyPS5\core\libs\prx\libSceIcu library umbrella
_ZNK6icu_6813ParsePosition17getDynamicClassIDEv_nid_postfix: core\libs\prx\libSceIcu\include\RttiClassIds.hpp is not included by D:\a\AnyPS5\AnyPS5\core\libs\prx\libSceIcu library umbrella
_ZNK6icu_6810UnicodeSet17getDynamicClassIDEv_nid_postfix: core\libs\prx\libSceIcu\include\RttiClassIds.hpp is not included by D:\a\AnyPS5\AnyPS5\core\libs\prx\libSceIcu library umbrella
_ZN6icu_6810UnicodeSet16getStaticClassIDEv_nid_postfix: core\libs\prx\libSceIcu\include\RttiClassIds.hpp is not included by D:\a\AnyPS5\AnyPS5\core\libs\prx\libSceIcu library umbrella
_ZNK6icu_6813UnicodeString17getDynamicClassIDEv_nid_postfix: core\libs\prx\libSceIcu\include\RttiClassIds.hpp is not included by D:\a\AnyPS5\AnyPS5\core\libs\prx\libSceIcu library umbrella
_ZN6icu_6814UnicodeFunctor16getStaticClassIDEv_nid_postfix: core\libs\prx\libSceIcu\include\RttiClassIds.hpp is not include
```
