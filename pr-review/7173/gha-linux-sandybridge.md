# #7173 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46622170918
head bcfb6265d7 merged into main 483b81fb5a as 5a625e67e1; runner ubuntu24 20261122.23.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
71 of 1149 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 103s
build rc 0 in 12s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 1149; run 2: rerun of run 1 failures: 0% tests passed, 3 tests failed out of 3
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: adx_lowering

## failure output
```
878/1149 Test  #878: adx_lowering ..............................................................................................................***Exception: SegFault  0.28 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  882: shift_lowering
 879/1149 Test  #881: bls_lowering ..............................................................................................................   Passed    0.25 sec
          Start  883: bitfield_lowering
 880/1149 Test  #862: title_run .................................................................................................................   Passed    2.11 sec
          Start  884: count_lowering
 881/1149 Test  #861: frame_replay_compare ......................................................................................................   Passed    2.25 sec
          Start  885: movbe_lowering
 882/1149 Test  #884: count_lowering ............................................................................................................   Passed    0.24 sec
          Start  886: avx2_twin_lowering
 883/1149 Test  #886: avx2_twin_lowering ........................................................................................................   Passed    0.03 sec
          Start  887: lane_split_lowering
 884/1149 Test  #885: movbe_lowering ............................................................................................................   Passed    0.27 sec
          Start  888: permute_lowering
 885/1149 Test  #888: permute_lowering ..........................................................................................................   Passed    0.06 sec
          Start  889: widen_broadcast_lowering
 886/1149 Test  #889: widen_broadcast_lowering ..................................................................................................   Passed    0.07 sec
          Start  890: masked_store_lowering
 887/1149 Test  #890: masked_store_lowering .....................................................................................................   Passed    0.06 sec
          Start  891: mulx_lowering
 888/1149 Test  #883: bitfield_lowering .........................................................................................................   Passed    0.97 sec
          Start  892: relinker_conversion
 889/1149 Test  #887: lane_split_lowering .......................................................................................................   Passed    0.55 sec
          Start  893: native_path
 924/1149 Test  #922: amd64_only_converter ......................................................................................................***Exception: SegFault  0.40 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  928: linux_gnu_segments
 925/1149 Test  #926: windows_executable_exports ................................................................................................   Passed    0.09 sec
          Start  929: linux_tls_alignment
 926/1149 Test  #927: windows_fixed_base ........................................................................................................   Passed    0.12 sec
          Start  930: elf_offsets
 927/1149 Test  #928: linux_gnu_segments ........................................................................................................   Passed    0.11 sec
          Start  931: conversion_diagnostics
 928/1149 Test  #929: linux_tls_alignment .......................................................................................................   Passed    0.12 sec
          Start  932: dynamic_segment
 929/1149 Test  #930: elf_offsets ...............................................................................................................   Passed    0.11 sec
          Start  933: rela_size
 930/1149 Test  #931: conversion_diagnostics ....................................................................................................   Passed    0.15 sec
          Start  934: none_relocations
 931/1149 Test  #933: rela_size .................................................................................................................   Passed    0.19 sec
          Start  935: guest_none_relocations_plain_linux
 932/1149 Test  #932: dynamic_segment ...........................................................................................................   Passed    0.29 sec
          Start  936: guest_none_relocations_plain_windows
 933/1149 Test  #936: guest_none_relocations_plain_windows ......................................................................................   Passed    0.07 sec
          Start  937: guest_none_relocations_plain_macos
 934/1149 Test  #934: none_relocations ..........................................................................................................   Passed    0.30 sec
          Start  938: guest_none_relocations_plain_rejected
 935/1149 Test  #935: guest_none_relocations_plain_linux ........................................................................................   Passed    0.17 sec
          Start  939: guest_none_relocations_sce_linux
 909/1149 Test  #907: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.38 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start  913: file_reader_prefix
 910/1149 Test  #912: file_identity .............................................................................................................   Passed    0.05 sec
          Start  914: param_json_utf8
 911/1149 Test  #913: file_reader_prefix ........................................................................................................   Passed    0.06 sec
          Start  915: symlink_file_writer_binary
 912/1149 Test  #914: param_json_utf8 .......................................................
```
