# #28671 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47026366280
head b3d640e127 merged into main 6a7918a6bc as 99b5a12033; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
71 of 1149 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 104s
build rc 0 in 113s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 1149; run 2: rerun of run 1 failures: 0% tests passed, 3 tests failed out of 3
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: xsave_lowering

## failure output
```
923/1149 Test  #922: amd64_only_converter ......................................................................................................***Exception: SegFault  0.42 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  927: windows_fixed_base
 924/1149 Test  #925: cli_help ..................................................................................................................   Passed    0.08 sec
          Start  928: linux_gnu_segments
 925/1149 Test  #926: windows_executable_exports ................................................................................................   Passed    0.11 sec
          Start  929: linux_tls_alignment
 926/1149 Test  #928: linux_gnu_segments ........................................................................................................   Passed    0.10 sec
          Start  930: elf_offsets
 927/1149 Test  #927: windows_fixed_base ........................................................................................................   Passed    0.13 sec
          Start  931: conversion_diagnostics
 928/1149 Test  #929: linux_tls_alignment .......................................................................................................   Passed    0.12 sec
          Start  932: dynamic_segment
 929/1149 Test  #930: elf_offsets ...............................................................................................................   Passed    0.12 sec
          Start  933: rela_size
 930/1149 Test  #931: conversion_diagnostics ....................................................................................................   Passed    0.16 sec
          Start  934: none_relocations
 931/1149 Test  #933: rela_size .................................................................................................................   Passed    0.21 sec
          Start  935: guest_none_relocations_plain_linux
 932/1149 Test  #932: dynamic_segment ...........................................................................................................   Passed    0.32 sec
          Start  936: guest_none_relocations_plain_windows
 933/1149 Test  #936: guest_none_relocations_plain_windows ......................................................................................   Passed    0.07 sec
          Start  937: guest_none_relocations_plain_macos
 934/1149 Test  #934: none_relocations ..........................................................................................................   Passed    0.31 sec
          Start  938: guest_none_relocations_plain_rejected
 909/1149 Test  #907: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.36 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  913: file_reader_prefix
 910/1149 Test  #912: file_identity .............................................................................................................   Passed    0.05 sec
          Start  914: param_json_utf8
 911/1149 Test  #913: file_reader_prefix ........................................................................................................   Passed    0.05 sec
          Start  915: symlink_file_writer_binary
 912/1149 Test  #914: param_json_utf8 ...........................................................................................................   Passed    0.20 sec
          Start  916: symlink_file_writer_text
 913/1149 Test  #915: symlink_file_writer_binary ................................................................................................   Passed    0.19 sec
          Start  917: file_writer_binary
 914/1149 Test  #916: symlink_file_writer_text ..................................................................................................   Passed    0.18 sec
          Start  918: file_writer_text
 915/1149 Test  #917: file_writer_binary ........................................................................................................   Passed    0.26 sec
          Start  919: linux_desktop_entry
 916/1149 Test  #919: linux_desktop_entry .......................................................................................................   Passed    0.06 sec
          Start  920: section_header_ranges
 917/1149 Test  #920: section_header_ranges .....................................................................................................   Passed    0.03 sec
          Start  921: linux_load_pages
 918/1149 Test  #918: file_writer_text ..........................................................................................................   Passed    0.28 sec
          Start  922: amd64_only_converter
 919/1149 Test  #921: linux_load_pages ..........................................................................................................   Passed    0.38 sec
          Start  923: call_site_resolver
 920/1149 Test  #923: call_site_resolver ........................................................................................................   Passed    0.03 sec
          Start  924: decoder_length
 889/1149 Test  #890: xsave_lowering ............................................................................................................***Exception: SegFault  0.28 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  893: native_path
 890/1149 Test  #893: native_path ...............................................................................................................   Passed    0.05 sec
          Start  894: relinker_game_patch
 891/1149 Test  #894: relinker_game_patch .......................................................................................................   Passed    0.28 sec
          Start  895: call_registry_writer
 892/1149 Test  #895: call_registry_writer ................................................
```
