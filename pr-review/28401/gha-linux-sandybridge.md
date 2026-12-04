# #28401 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47226226806
head f9d57efc08 merged into main 5ff6ec4365 as 92c4722756; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
70 of 1148 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 154s
build rc 0 in 29s, failed targets 0; run 1: 99% tests passed, 4 tests failed out of 1148; run 2: rerun of run 1 failures: 0% tests passed, 4 tests failed out of 4
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: andn_lowering mulx_lowering

## failure output
```
921/1148 Test  #921: amd64_only_converter ......................................................................................................***Exception: SegFault  0.85 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  925: windows_executable_exports
 922/1148 Test  #924: cli_help ..................................................................................................................   Passed    0.13 sec
          Start  926: windows_fixed_base
 923/1148 Test  #925: windows_executable_exports ................................................................................................   Passed    0.15 sec
          Start  927: linux_gnu_segments
 924/1148 Test  #926: windows_fixed_base ........................................................................................................   Passed    0.21 sec
          Start  928: linux_tls_alignment
 925/1148 Test  #927: linux_gnu_segments ........................................................................................................   Passed    0.16 sec
          Start  929: elf_offsets
 926/1148 Test  #928: linux_tls_alignment .......................................................................................................   Passed    0.15 sec
          Start  930: conversion_diagnostics
 927/1148 Test  #929: elf_offsets ...............................................................................................................   Passed    0.20 sec
          Start  931: dynamic_segment
 928/1148 Test  #930: conversion_diagnostics ....................................................................................................   Passed    0.27 sec
          Start  932: rela_size
 929/1148 Test  #890: mulx_lowering .............................................................................................................***Exception: SegFault  5.30 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  933: none_relocations
 930/1148 Test  #931: dynamic_segment ...........................................................................................................   Passed    0.57 sec
          Start  934: guest_none_relocations_plain_linux
 931/1148 Test  #932: rela_size .................................................................................................................   Passed    0.42 sec
          Start  935: guest_none_relocations_plain_windows
 879/1148 Test  #878: andn_lowering .............................................................................................................***Exception: SegFault  0.71 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  883: count_lowering
 880/1148 Test  #883: count_lowering ............................................................................................................   Passed    0.45 sec
          Start  884: movbe_lowering
 881/1148 Test  #862: title_run .................................................................................................................   Passed    3.58 sec
          Start  885: avx2_twin_lowering
 882/1148 Test  #885: avx2_twin_lowering ........................................................................................................   Passed    0.05 sec
          Start  886: lane_split_lowering
 883/1148 Test  #884: movbe_lowering ............................................................................................................   Passed    0.49 sec
          Start  887: permute_lowering
 884/1148 Test  #887: permute_lowering ..........................................................................................................   Passed    0.10 sec
          Start  888: widen_broadcast_lowering
 885/1148 Test  #888: widen_broadcast_lowering ..................................................................................................   Passed    0.11 sec
          Start  889: masked_store_lowering
 886/1148 Test  #889: masked_store_lowering .....................................................................................................   Passed    0.10 sec
          Start  890: mulx_lowering
 887/1148 Test  #886: lane_split_lowering .......................................................................................................   Passed    0.95 sec
          Start  891: relinker_conversion
 888/1148 Test  #882: bitfield_lowering .........................................................................................................   Passed    1.85 sec
          Start  892: native_path
 889/1148 Test  #892: native_path ...............................................................................................................   Passed    0.05 sec
          Start  893: relinker_game_patch
 890/1148 Test  #893: relinker_game_patch .......................................................................................................   Passed    0.33 sec
          Start  894: call_registry_writer
 929/1148 Test  #890: mulx_lowering .............................................................................................................***Exception: SegFault  5.30 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  933: none_relocations
 930/1148 Test  #931: dynamic_segment ...........................................................................................................   Passed    0.57 sec
          Start  934: guest_none_relocations_plain_linux
 931/1148 Test  #932: rela_size .................................................................................................................   Passed    0.42 sec
          Start  935: guest_none_relocations_plain_windows
 932/1148 Test  #935: guest_none_relocations_plain_windows ......................................................................................   Passed    0.12 sec
          Start  936: guest_none_relocations_plain_macos
 93
```
