# #28503 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46727663824
head 7a4dbd5440 merged into main 1891347284 as bf31a2925d; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 23s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 1172; run 2: 99% tests passed, 4 tests failed out of 1172
failing on main too: none
new failures: shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text

## failure output
```
2/1172 Test    #1: shader_cache_file_read ....................................................................................................***Failed    0.07 sec
5 cache file read cases passed
cannot replace cache path with retained reader

   3/1172 Test    #4: shader_ssa_pass_reads .....................................................................................................   Passed    0.04 sec
          Start    6: pad_command_file
          Start    7: pad_recording
   4/1172 Test    #5: shader_image_overwrite_proof ..............................................................................................   Passed    0.04 sec
          Start    8: pad_input_script
   5/1172 Test    #7: pad_recording .............................................................................................................   Passed    0.03 sec
          Start    9: mingw_host_only_test_targets
   6/1172 Test    #6: pad_command_file ..........................................................................................................   Passed    0.05 sec
          Start   10: patch_lib_atrac9
   7/1172 Test    #8: pad_input_script ..........................................................................................................   Passed    0.03 sec
          Start   11: build_changed_guest_tests
   8/1172 Test    #3: shader_ir_use_rewrite .....................................................................................................   Passed    0.15 sec
          Start   12: shader_cache_native_paths
   9/1172 Test   #10: patch_lib_atrac9 ..........................................................................................................   Passed    0.80 sec
          Start   13: shader_cache_runtime_sources
  10/1172 Test   #12: shader_cache_native_paths .................................................................................................   Passed    1.11 sec
          Start   14: shader_cache_runtime_sources_shard_1
  11/1172 Test    #9: mingw_host_only_test_targets ..............................................................................................   Passed    3.00 sec
          Start   15: shader_cache_runtime_sources_shard_2
  12/1172 Test   #11: build_changed_guest_tests .................................................................................................   Passed    9.71 sec
          Start   16: shader_cache_runtime_sources_shard_3
  13/1172 Test   #13: shader_cache_runtime_sources ..............................................................................................   Passed    9.91 sec
--
   1/1172 Test    #1: shader_cache_file_read ....................................................................................................***Failed    0.03 sec
5 cache file read cases passed
cannot replace cache path with retained reader

          Start  190: performance_bisect
   2/1172 Test  #938: windows_file_writer_binary ................................................................................................***Failed    0.03 sec
A write leaked or removed a staging directory

          Start  258: check_main_sync_CheckMainSyncGitTests
   3/1172 Test  #940: windows_file_writer_failure_binary ........................................................................................***Failed    0.02 sec
The staged data has broader or different access than the target

   4/1172 Test  #939: windows_file_writer_text ..................................................................................................***Failed    0.03 sec
 936/1172 Test  #938: windows_file_writer_binary ................................................................................................***Failed    0.04 sec
A write leaked or removed a staging directory

          Start  940: windows_file_writer_failure_binary
 937/1172 Test  #940: windows_file_writer_failure_binary ........................................................................................***Failed    0.02 sec
The staged data has broader or different access than the target

          Start  941: windows_file_writer_failure_text
 938/1172 Test  #939: windows_file_writer_text ..................................................................................................***Failed    0.03 sec
A write leaked or removed a staging directory

          Start  942: section_header_ranges
 939/1172 Test  #942: section_header_ranges .....................................................................................................   Passed    0.02 sec
          Start  943: linux_load_pages
 940/1172 Test  #941: windows_file_writer_failure_text ..........................................................................................   Passed    0.06 sec
          Start  944: amd64_only_converter
 941/1172 Test  #944: amd64_only_converter ......................................................................................................   Passed    0.02 sec
          Start  945: call_site_resolver
 942/1172 Test  #945: call_site_resolver ........................................................................................................   Passed    0.02 sec
          Start  946: decoder_length
 943/1172 Test  #946: decoder_length ............................................................................................................   Passed    0.04 sec
          Start  947: cli_help
 944/1172 Test  #943: linux_load_pages ..........................................................................................................   Passed    0.19 sec
          Start  948: windows_executable_exports
 945/1172 Test  #948: windows_executable_exports ................................................................................................   Passed    0.27 sec
          Start  949: windows_fixed_base
--
   2/1172 Test  #938: windows_file_writer_binary ................................................................................................***Failed    0.
```
