# #12910 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47523352264
head 1372b5ece4 merged into main 39c6857a2c as 2356f7050f; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 1 in 535s, failed targets 1; run 1: 99% tests passed, 3 tests failed out of 7695; run 2: 99% tests passed, 4 tests failed out of 7695
failing on main too: none
new failures: function_symbol_roots_rejected leb128_bounds unwind_record_bounds
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## build errors
```
FAILED: [code=1] core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/relinker/domain/include -ID:/a/AnyPS5/AnyPS5/core/relinker/relinker/include -ID:/a/AnyPS5/AnyPS5/core/relinker/elfpatcher/include -ID:/a/AnyPS5/AnyPS5/core/relinker/codegen/include -ID:/a/AnyPS5/AnyPS5/core/relinker/io/include -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fzero-init-padding-bits=all -MD -MT core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.obj -MF core\relinker\CMakeFiles\unwind_record_bounds_tests.dir\relinker\tests\UnwindRecordBoundsTests.cpp.obj.d -o core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp
D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:1137:35: error: redeclaration of 'std::vector<unsigned char> validLsdaBytes'
 1137 |         std::vector<std::uint8_t> validLsdaBytes(0x400, 0);
      |                                   ^~~~~~~~~~~~~~
D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:523:14: note: 'std::vector<unsigned char> validLsdaBytes' previously declared here
  523 |         auto validLsdaBytes = Fixture();
      |              ^~~~~~~~~~~~~~
```

## failure output
```
4263/7695 Test #4045: agc_pipeline_cache_mapped_stress ..........................................................................................   Passed   20.68 sec
          Start 4279: guest_ajm
4264/7695 Test #4276: agcvsh_packet_writer ......................................................................................................   Passed    0.04 sec
          Start 4280: guest_ajm_aac_multichannel
4265/7695 Test #4278: atrac9_config_data ........................................................................................................   Passed    0.02 sec
          Start 4281: guest_ajm_vibration
4266/7695 Test #4281: guest_ajm_vibration .......................................................................................................   Passed    0.03 sec
          Start 4282: guest_ajm_driver_queries
4267/7695 Test #4280: guest_ajm_aac_multichannel ................................................................................................   Passed    0.06 sec
          Start 4283: guest_ajm_wvorbis
4268/7695 Test #4282: guest_ajm_driver_queries ..................................................................................................   Passed    0.03 sec
          Start 4284: guest_ajm_initialize_context_pointer
4269/7695 Test #4283: guest_ajm_wvorbis .........................................................................................................   Passed    0.02 sec
          Start 4285: guest_ajm_wvorbis_header_pointer
4270/7695 Test #4284: guest_ajm_initialize_context_pointer ......................................................................................   Passed    0.02 sec
          Start 4286: guest_ajm_batch_error_dump
4271/7695 Test #4285: guest_ajm_wvorbis_header_pointer ..........................................................................................   Passed    0.02 sec
          Start 4287: guest_ajm_batch_job_guest_pointers
4272/7695 Test #4286: guest_ajm_batch_error_dump ................................................................................................   Passed    0.02 sec
          Start 4288: guest_ajmi_inline_guest_pointers
4273/7695 Test #4253: agc_shader_prebuilt_discovery_extended-long ...............................................................................   Passed    0.29 sec
          Start 4289: guest_ajmi_batch_inline_unpatched
4274/7695 Test #4287: guest_ajm_batch_job_guest_pointers ........................................................................................   Passed    0.02 sec
          Start 4290: guest_ajmi_batch_run_unpatched
4275/7695 Test #4288: guest_ajmi_inline_guest_pointers ..........................................................................................   Passed    0.02 sec
          Start 4291: guest_ajmi_batch_control_unpatched
--
  16/7695 Test #4045: agc_pipeline_cache_mapped_stress ..........................................................................................***Timeout  25.05 sec

          Start  372: pr_overlap_exports
  17/7695 Test  #226: conventions_debt_fragments ................................................................................................   Passed   17.49 sec
          Start 4441: guest_avplayer
  18/7695 Test  #892: test_executable_manifests .................................................................................................   Passed   14.56 sec
          Start  384: pr_overlap_merge_bases
  19/7695 Test  #244: rebase_verify .............................................................................................................   Passed   15.65 sec
          Start  224: conventions_unknown_nids
  20/7695 Test  #372: pr_overlap_exports ........................................................................................................   Passed   14.41 sec
          Start 4492: guest_ces_wide_module_shard_0
  21/7695 Test #4441: guest_avplayer ............................................................................................................   Passed   15.76 sec
          Start 4487: guest_ces_wide_shard_0
7465/7695 Test #7499: function_symbol_roots_rejected ............................................................................................***Failed    0.30 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 363, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 356, in main
    rejected_cases(relinker, work)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 339, in rejected_cases
    assert run.returncode == 2 and diagnostic in run.stderr, (name, target, run.returncode, run.stderr)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: ('oversized-fde', 'windows', 2, 'FAIL: Strict filter: FDE function range outside text segment (offset 0x910)\nInput: D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-function-symbol-roots-siu51ccb\\oversized-fde-windows-roots\\input.elf\n')

          Start 7500: tls_function_coverage_metadata
7466/7695 Test #7497: function_symbol_roots_executable ..........................................................................................   Passed    0.48 sec
          Start 7501: tls_function_coverage_padding
7467/7695 Test #7501: tls_function_coverage_padding .............................................................................................   Passed    0.17 sec
          Start 7502: tls_function_coverage_register_loads
7468/7695 Test #7498: function_symbol_roots_module ..............................................................................................   Passed    0.74 sec
          Start 7503: tls_function_coverage_displacement_bounds
7469/7695 Test #7503: tls_function_coverage_displacement_bounds .................................................
```
