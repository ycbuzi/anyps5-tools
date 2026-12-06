# #25483 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47593772401
head 119879308f merged into main d89e8c4fb4 as f6429c6942; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1172 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 103s
build rc 0 in 24s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 1172; run 2: rerun of run 1 failures: 0% tests passed, 3 tests failed out of 3
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: relinker_game_patch

## failure output
```
941/1172 Test  #939: amd64_only_converter ......................................................................................................***Exception: SegFault  0.41 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  945: executable_module_imports_unnamed
 942/1172 Test  #938: linux_load_pages ..........................................................................................................   Passed    0.47 sec
          Start  946: executable_module_imports_rejected
 943/1172 Test  #945: executable_module_imports_unnamed .........................................................................................   Passed    0.18 sec
          Start  947: windows_fixed_base
 944/1172 Test  #944: executable_module_imports_resolved ........................................................................................   Passed    0.27 sec
          Start  948: linux_gnu_segments
 945/1172 Test  #947: windows_fixed_base ........................................................................................................   Passed    0.10 sec
          Start  949: linux_tls_alignment
 946/1172 Test  #946: executable_module_imports_rejected ........................................................................................   Passed    0.28 sec
          Start  950: elf_offsets
 947/1172 Test  #948: linux_gnu_segments ........................................................................................................   Passed    0.08 sec
          Start  951: conversion_diagnostics
 948/1172 Test  #949: linux_tls_alignment .......................................................................................................   Passed    0.09 sec
          Start  952: dynamic_segment
 949/1172 Test  #950: elf_offsets ...............................................................................................................   Passed    0.10 sec
          Start  953: rela_size
 950/1172 Test  #951: conversion_diagnostics ....................................................................................................   Passed    0.15 sec
          Start  954: none_relocations
 951/1172 Test  #953: rela_size .................................................................................................................   Passed    0.21 sec
          Start  955: guest_none_relocations_plain_linux
 952/1172 Test  #952: dynamic_segment ...........................................................................................................   Passed    0.31 sec
          Start  956: guest_none_relocations_plain_windows
 929/1172 Test  #924: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.52 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  933: symlink_file_writer_text
 930/1172 Test  #932: symlink_file_writer_binary ................................................................................................   Passed    0.35 sec
          Start  934: file_writer_binary
 931/1172 Test  #933: symlink_file_writer_text ..................................................................................................   Passed    0.35 sec
          Start  935: file_writer_text
 932/1172 Test  #934: file_writer_binary ........................................................................................................   Passed    0.29 sec
          Start  936: linux_desktop_entry
 933/1172 Test  #935: file_writer_text ..........................................................................................................   Passed    0.29 sec
          Start  937: section_header_ranges
 934/1172 Test  #936: linux_desktop_entry .......................................................................................................   Passed    0.06 sec
          Start  938: linux_load_pages
 935/1172 Test  #937: section_header_ranges .....................................................................................................   Passed    0.03 sec
          Start  939: amd64_only_converter
 936/1172 Test  #908: mulx_lowering .............................................................................................................   Passed    2.45 sec
          Start  940: call_site_resolver
 937/1172 Test  #940: call_site_resolver ........................................................................................................   Passed    0.03 sec
          Start  941: decoder_length
 938/1172 Test  #941: decoder_length ............................................................................................................   Passed    0.08 sec
          Start  942: cli_help
 939/1172 Test  #942: cli_help ..................................................................................................................   Passed    0.07 sec
          Start  943: windows_executable_exports
 940/1172 Test  #943: windows_executable_exports ................................................................................................   Passed    0.07 sec
          Start  944: executable_module_imports_resolved
 908/1172 Test  #911: relinker_game_patch .......................................................................................................***Failed    0.22 sec
accepted: expected `Instruction truncated after prefixes`

          Start  912: call_registry_writer
 909/1172 Test  #912: call_registry_writer ......................................................................................................   Passed    0.04 sec
          Start  913: code_instruction_collector_address_size
 910/1172 Test  #909: relinker_conversion .......................................................................................................   Passed    0.51 sec
          Start  914: elf_reader_bounds
 911/1172 Test  #913: code_instruction_collector_address_size ..................
```
