# #29548 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47817885303
head e77fa0404e merged into main 65164012bc as a5603eeb43; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1210 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 113s
build rc 0 in 20s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 1210; run 2: rerun of run 1 failures: 0% tests passed, 3 tests failed out of 3
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: reloc_table_bounds

## failure output
```
979/1210 Test  #975: amd64_only_converter ......................................................................................................***Exception: SegFault  0.52 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  983: windows_fixed_base
 980/1210 Test  #981: executable_module_imports_unnamed .........................................................................................   Passed    0.13 sec
          Start  984: linux_gnu_segments
 981/1210 Test  #983: windows_fixed_base ........................................................................................................   Passed    0.13 sec
          Start  985: linux_tls_alignment
 982/1210 Test  #985: linux_tls_alignment .......................................................................................................   Passed    0.09 sec
          Start  986: elf_offsets
 983/1210 Test  #984: linux_gnu_segments ........................................................................................................   Passed    0.22 sec
          Start  987: conversion_diagnostics
 984/1210 Test  #982: executable_module_imports_rejected ........................................................................................   Passed    0.29 sec
          Start  988: dynamic_segment
 985/1210 Test  #986: elf_offsets ...............................................................................................................   Passed    0.10 sec
          Start  989: rela_size
 986/1210 Test  #987: conversion_diagnostics ....................................................................................................   Passed    0.16 sec
          Start  990: none_relocations
 987/1210 Test  #989: rela_size .................................................................................................................   Passed    0.26 sec
          Start  991: guest_none_relocations_plain_linux
 988/1210 Test  #988: dynamic_segment ...........................................................................................................   Passed    0.36 sec
          Start  992: guest_none_relocations_plain_windows
 989/1210 Test  #992: guest_none_relocations_plain_windows ......................................................................................   Passed    0.10 sec
          Start  993: guest_none_relocations_plain_macos
 990/1210 Test  #991: guest_none_relocations_plain_linux ........................................................................................   Passed    0.20 sec
          Start  994: guest_none_relocations_plain_rejected
 962/1210 Test  #960: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.48 sec
frameless leaf spilling 0x10 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (47 steps); framed 0x19998 under the clobber (52 steps)
leaf reaching 0x28 below rsp: unframed 0x33330 alone and 0x8787878787878778 under the clobber (56 steps); framed 0x33330 under the clobber (61 steps)
leaf reading its saved rbx at +0x10 moved in place: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (46 steps); framed 0x2aaa8 under the clobber (51 steps)
leaf taking the address of a slot 0x20 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (48 steps); framed 0x19998 under the clobber (53 steps)
inflate_fast-shaped leaf allocating 0x40 after six pushes: unframed 0x11110 alone and 0x9696969696976360 under the clobber (46 steps); framed 0x11110 under the clobber (51 steps)
leaf transferring a red-zone spill through xmm4 with movq: unframed 0x1111 alone and 0xa5a5a5a5a5a5a5a5 under the clobber (15 steps); framed 0x1111 under the clobber (20 steps)
frameless leaf spilling 0x10 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (47 steps); framed 0x19998 under the clobber (52 steps)
leaf reaching 0x28 below rsp: unframed 0x33330 alone and 0x8787878787878778 under the clobber (56 steps); framed 0x33330 under the clobber (61 steps)
leaf reading its saved rbx at +0x10 moved in place: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (46 steps); framed 0x2aaa8 under the clobber (51 steps)
leaf taking the address of a slot 0x20 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (48 steps); framed 0x19998 under the clobber (53 steps)
inflate_fast-shaped leaf allocating 0x40 after six pushes: unframed 0x11110 alone and 0x9696969696976360 under the clobber (46 steps); framed 0x11110 under the clobber (51 steps)
leaf transferring a red-zone spill through xmm4 with movq: unframed 0x1111 alone and 0xa5a5a5a5a5a5a5a5 under the clobber (15 steps); framed 0x1111 under the clobber (20 steps)
inflate_fast-shaped leaf with operands at rsp and at 0x60 shifted by 0x20: unframed 0x19998 alone and 0x969696969697ebe8 under the clobber (44 steps); framed 0x19998 under the clobber (59 steps)
leaf shifted by the whole red zone reading its saved rbx at +0x8: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (47 steps); framed 0x2aaa8 under the clobber (68 steps)
inflate_fast-shaped leaf comparing at rsp between an add and a jne: unframed 0xcccc alone and 0x9696969696971f1c under the clobber (51 steps); framed 0xcccc under the clobber (64 steps)
leaf comparing at rsp after a load below rsp that heads its loop: unframed 0xcccc alone and 0x9696969696971f1c under the clobber (47 steps); framed 0xcccc under the clobber (60 steps)
leaf without pushes spilling 0x10 below rsp and adding a spill before its ret: unframed 0x1aaa9 alone and 0xfffffffffffffff5 under the clobber (42 steps); framed 0x1aaa9 under the clobber (47 steps)
leaf pushing only rbx, spilling below rsp and adding rbx before its pop: unframed 0x1bbba alone and 0x2d2d2d2d2d2e605a under the clobber (44 steps); framed 0x1bbba under the clobber (49 steps)
frame-pointer leaf without other push
```
