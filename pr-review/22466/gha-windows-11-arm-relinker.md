# #22466 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45364740368
head 8da1d572bc merged into main 2bb04425d5 as 96a76bc350; runner win11-vs2026-arm64 20261115.219.1; WinLibs GCC 15.2.0
build rc 1 in 45s, failed targets 1; run 1: 81% tests passed, 211 tests failed out of 1119; run 2: 100% tests passed, 0 tests failed out of 5
failing on main too: none
new failures: annotate_guest_module call_registry call_zero_padding cli_help code_analysis_address_data conversion_diagnostics copy_relocations dry_run_failures dry_run_formats dry_run_modules dry_run_patches duplicate_relocations dynamic_segment dynamic_table_bounds elf_header elf_offsets embedded_data_syscalls empty_tls entry_point_bounds executable_export_attributes executable_export_bounds executable_segments executable_tls_relocations function_symbol_roots_executable function_symbol_roots_module function_symbol_roots_rejected game_patches gnu_hash_analysis gs_trap_entry_roots guest_absolute_symbols guest_deferred_dependencies guest_embedded_data_syscalls guest_empty_loads guest_export_lookup guest_gnu_hash guest_host_libc guest_intel_trampolines guest_intel_trampolines_execution guest_load_start_module_defer guest_module_args guest_module_dir guest_module_directories guest_module_fini guest_module_identity guest_needed_modules guest_needed_nested_modules guest_none_relocations_plain_linux guest_none_relocations_plain_macos guest_none_relocations_plain_rejected guest_none_relocations_plain_windows guest_none_relocations_sce_linux guest_none_relocations_sce_macos guest_none_relocations_sce_rejected guest_none_relocations_sce_windows guest_null_headers guest_own_tls_relocations guest_registry guest_relative_section_symbols guest_relr_conversion guest_runpath guest_symbol_names guest_symbolic_modules guest_syscall_trap guest_tls guest_tls_export_references guest_trailing_note guest_unused_import_dependencies (Failed)         relinker guest_zero_finalizer guest_zero_initializer ignored_string_segments import_symbol_types init_array_roots input_file input_magic input_nonascii input_preservation interpreter_in_code jmprel_table_bounds linux_desktop_entry_output linux_dynamic_strings linux_eh_frame_header linux_entry_argv linux_executable_exports linux_fixed_base linux_gnu_segments linux_guest_congruent_loads linux_guest_named_imports linux_guest_qualified_imports (Failed)            relinker linux_guest_relro (Failed)                        relinker linux_guest_stack linux_guest_zero_address_exports (Failed)         relinker linux_input_program_headers linux_load_alignment linux_load_bounds linux_main_stack_entry linux_named_imports linux_program_header_order linux_tls_alignment linux_trace_imports long_paths macos_code_signature (Failed)                     relinker macos_empty_tls macos_executable_exports (Failed)                 relinker macos_fixed_base macos_gs_traps macos_guest_gs macos_guest_weak_exports (Failed)                 relinker macos_guest_weak_imports (Failed)                 relinker macos_output macos_tls_alu macos_tls_exports macos_tls_overlap macos_trace_imports mulx_conversion needed_libraries none_relocations null_symbol_relocations optional_plt optional_rela output_collisions overlapping_relocations patch_advisor_integration patch_advisor_json_integration patch_input_preservation_controls patch_input_preservation_linux patch_input_preservation_windows rela_bounds rela_size relinker_executables reloc_table_bounds relr_conversion replaced_plt_stubs_conversion restricted_undefined_symbols_executable_1 restricted_undefined_symbols_executable_6 restricted_undefined_symbols_executable_7 restricted_undefined_symbols_guest_1 restricted_undefined_symbols_guest_6 restricted_undefined_symbols_guest_7 sce_code_extent sce_code_gaps sce_module_code_extent sce_module_path sce_relro secondary_output_collisions select_tests_SelectBuildTests string_table_bounds syscall_number syscall_scanner tls_diagnostics tls_function_coverage_alu_adc (Failed)            tls_function_coverage tls_function_coverage_alu_add (Failed)            tls_function_coverage tls_function_coverage_alu_and (Failed)            tls_function_coverage tls_function_coverage_alu_cmp (Failed)            tls_function_coverage tls_function_coverage_alu_execution (Failed)      tls_function_coverage tls_function_coverage_alu_or (Failed)             tls_function_coverage tls_function_coverage_alu_sbb (Failed)            tls_function_coverage tls_function_coverage_alu_sub (Failed)            tls_function_coverage tls_function_coverage_alu_xor (Failed)            tls_function_coverage tls_function_coverage_displacement_bounds (Failed) tls_function_coverage tls_function_coverage_displacement_r0 (Failed)    tls_function_coverage tls_function_coverage_displacement_r1 (Failed)    tls_function_coverage tls_function_coverage_displacement_r10 (Failed)   tls_function_coverage tls_function_coverage_displacement_r11 (Failed)   tls_function_coverage tls_function_coverage_displacement_r12 (Failed)   tls_function_coverage tls_function_coverage_displacement_r13 (Failed)   tls_function_coverage tls_function_coverage_displacement_r14 (Failed)   tls_function_coverage tls_function_coverage_displacement_r15 (Failed)   tls_function_coverage tls_function_coverage_displacement_r2 (Failed)    tls_function_coverage tls_function_coverage_displacement_r3 (Failed)    tls_function_coverage tls_function_coverage_displacement_r5 (Failed)    tls_function_coverage tls_function_coverage_displacement_r6 (Failed)    tls_function_coverage tls_function_coverage_displacement_r7 (Failed)    tls_function_coverage tls_function_coverage_displacement_r8 (Failed)    tls_function_coverage tls_function_coverage_displacement_r9 (Failed)    tls_function_coverage tls_function_coverage_gs_non_memory (Failed)      tls_function_coverage tls_function_coverage_gs_traps (Failed)           tls_function_coverage tls_function_coverage_gs_traps_implicit (Failed)  tls_function_coverage tls_function_coverage_metadata (Failed)           tls_function_coverage tls_function_coverage_moved_branch (Failed)       tls_function_coverage tls_function_coverage_padding (Failed)            tls_function_coverage tls_function_coverage_register_address_loads (Failed) tls_function_coverage tls_function_coverage_register_loads (Failed)     tls_function_coverage tls_function_coverage_rejected (Failed)           tls_function_coverage tls_initial_image to_intel_linux_stubs to_rosetta unused_filter_fallthrough_padding unused_filter_indirect weak_imports windows_address_space windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_extended_paths windows_fixed_base windows_guest_weak_imports windows_gui windows_icon windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_named_imports windows_process_parameters windows_runpath windows_sparse_load windows_tls_protected_entries windows_tls_thread_pointer windows_tls_zero_fill windows_trace_imports windows_working_directory
failed in one of the two runs only (not counted): build_changed_guest_tests

## build errors
```
FAILED: [code=1] core/relinker/relinker.exe 
C:\Windows\system32\cmd.exe /C "cd . && C:\winlibs\mingw64\bin\g++.exe -O3 -DNDEBUG -static -static-libgcc -static-libstdc++ -municode -specs=C:/a/AnyPS5/AnyPS5/build/no-default-manifest.specs core/relinker/CMakeFiles/relinker_resources.dir/relinker.rc.obj core/relinker/CMakeFiles/relinker.dir/main.cpp.obj core/relinker/CMakeFiles/relinker.dir/cli/src/CliArgs.cpp.obj core/relinker/CMakeFiles/relinker.dir/cli/src/Autorun.cpp.obj core/relinker/CMakeFiles/relinker.dir/elfpatcher/src/linux/LinuxDesktopEntryWriter.cpp.obj core/relinker/CMakeFiles/relinker.dir/__/libs/prx/libkernel/AppMetadata/src/ParamJsonParser.cpp.obj core/relinker/CMakeFiles/relinker.dir/io/src/FileReader.cpp.obj core/relinker/CMakeFiles/relinker.dir/io/src/FileWriter.cpp.obj core/relinker/CMakeFiles/relinker.dir/cli/src/NativeModules.cpp.obj -o core\relinker\relinker.exe -Wl,--out-implib,core\relinker\librelinker.dll.a -Wl,--major-image-version,0,--minor-image-version,0  core/relinker/librelinker_core.a  -lkernel32 -luser32 -lgdi32 -lwinspool -lshell32 -lole32 -loleaut32 -luuid -lcomdlg32 -ladvapi32 && cd ."
g++.exe: fatal error: cannot read spec file 'C:/a/AnyPS5/AnyPS5/build/no-default-manifest.specs': No such file or directory
compilation terminated.
ninja: build stopped: cannot make progress due to previous errors.
```

## failure output
```
1014/1119 Test #1015: annotate_guest_module .....................................................................................................***Failed    0.30 sec
Traceback (most recent call last):
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_annotate_guest_module.py", line 53, in <module>
    sys.exit(main())
             ~~~~^^
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_annotate_guest_module.py", line 34, in main
    imported = parsed(convert(root / "imports", [], [JUMP_SLOT]))
                      ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_annotate_guest_module.py", line 18, in convert
    result = subprocess.run([sys.argv[1], str(root / "in" / "eboot.bin"), str(root / "out" / "app.elf")],
                            capture_output=True, text=True, timeout=120)
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\subprocess.py", line 555, in run
    with Popen(*popenargs, **kwargs) as process:
         ~~~~~^^^^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\subprocess.py", line 1040, in __init__
    self._execute_child(args, executable, preexec_fn, close_fds,
    ~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                        pass_fds, cwd, env,
                        ^^^^^^^^^^^^^^^^^^^
    ...<5 lines>...
                        gid, gids, uid, umask,
                        ^^^^^^^^^^^^^^^^^^^^^^
                        start_new_session, process_group)
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\subprocess.py", line 1555, in _execute_child
    hp, ht, pid, tid = _winapi.CreateProcess(executable, args,
--
 116/1119 Test #1015: annotate_guest_module .....................................................................................................***Failed    0.24 sec
Traceback (most recent call last):
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_annotate_guest_module.py", line 53, in <module>
    sys.exit(main())
             ~~~~^^
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_annotate_guest_module.py", line 34, in main
    imported = parsed(convert(root / "imports", [], [JUMP_SLOT]))
                      ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_annotate_guest_module.py", line 18, in convert
    result = subprocess.run([sys.argv[1], str(root / "in" / "eboot.bin"), str(root / "out" / "app.elf")],
                            capture_output=True, text=True, timeout=120)
  File "C:\hostedtoolcache\windows\Python\3.13.17\arm64\Lib\subprocess.py", line 555, in run
    with Popen(*popenargs, **kwargs) as process:
  11/1119 Test   #10: build_changed_guest_tests .................................................................................................   Passed   11.82 sec
          Start   15: shader_cache_runtime_sources_shard_3
  12/1119 Test   #14: shader_cache_runtime_sources_shard_2 ......................................................................................   Passed   11.23 sec
          Start   16: shader_cache_runtime_sources_shard_4
  13/1119 Test   #13: shader_cache_runtime_sources_shard_1 ......................................................................................   Passed   14.69 sec
          Start   17: shader_cache_runtime_sources_shard_5
  14/1119 Test   #12: shader_cache_runtime_sources ..............................................................................................   Passed   17.01 sec
          Start   18: shader_cache_runtime_sources_shard_6
  15/1119 Test   #16: shader_cache_runtime_sources_shard_4 ......................................................................................   Passed    9.07 sec
          Start   19: tools_nid_name_audit
  16/1119 Test   #15: shader_cache_runtime_sources_shard_3 ......................................................................................   Passed   12.45 sec
          Start   20: run_report_summary
  17/1119 Test   #19: tools_nid_name_audit ......................................................................................................   Passed    0.63 sec
          Start   21: pr_overlap_encoding
  18/1119 Test   #20: run_report_summary ........................................................................................................   Passed    1.74 sec
          Start   22: pr_overlap_dependencies
  19/1119 Test   #21: pr_overlap_encoding .......................................................................................................   Passed    1.36 sec
          Start   23: pr_overlap_tools
  20/1119 Test   #22: pr_overlap_dependencies ...................................................................................................   Passed    0.33 sec
          Start   24: pr_labels
  21/1119 Test   #24: pr_labels .................................................................................................................   Passed    0.33 sec
          Start   25: progress_history_date_window
  22/1119 Test   #25: progress_history_date_window ..............................................................................................   Passed    2.41 sec
          Start   26: pr_ready
  23/1119 Test   #26: pr_ready ..................................................................................................................   Passed    0.24 sec
          Start   27: pr_unchanged
--
 248/1119 Test   #10: build_changed_guest_tests .................................................................................................***Failed    7.86 sec
.........................test_build_changed_guest_tests.py: Command '['ctest', '--test-dir', 'C:\\Users\\RUNNER~1\\AppData\\Local\\Temp\\tmp852qbl_y\\build', '--output-on-failure', '--timeout', '120', '--parallel', '4', '--no-tests=error', '-I', 'C:\\Users\\RUNNER~1\\AppDat
```
