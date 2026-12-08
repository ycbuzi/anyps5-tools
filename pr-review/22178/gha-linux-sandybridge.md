# #22178 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47967658468
head d0ff6eaf6a merged into main 559774628b as 61c7dd63b6; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1218 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 131s
build rc 0 in 17s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 1218; run 2: rerun of run 1 failures: 0% tests passed, 3 tests failed out of 3
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: test_script_registration

## failure output
```
986/1218 Test  #983: amd64_only_converter ......................................................................................................***Exception: SegFault  0.60 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  990: executable_module_imports_rejected
 987/1218 Test  #989: executable_module_imports_unnamed .........................................................................................   Passed    0.17 sec
          Start  991: windows_fixed_base
 988/1218 Test  #988: executable_module_imports_resolved ........................................................................................   Passed    0.37 sec
          Start  992: linux_gnu_segments
 989/1218 Test  #991: windows_fixed_base ........................................................................................................   Passed    0.15 sec
          Start  993: linux_tls_alignment
 990/1218 Test  #990: executable_module_imports_rejected ........................................................................................   Passed    0.36 sec
          Start  994: elf_offsets
 991/1218 Test  #993: linux_tls_alignment .......................................................................................................   Passed    0.10 sec
          Start  995: conversion_diagnostics
 992/1218 Test  #994: elf_offsets ...............................................................................................................   Passed    0.11 sec
          Start  996: dynamic_segment
 993/1218 Test  #992: linux_gnu_segments ........................................................................................................   Passed    0.23 sec
          Start  997: rela_size
 994/1218 Test  #995: conversion_diagnostics ....................................................................................................   Passed    0.18 sec
          Start  998: none_relocations
 995/1218 Test  #997: rela_size .................................................................................................................   Passed    0.25 sec
          Start  999: guest_none_relocations_plain_linux
 996/1218 Test  #996: dynamic_segment ...........................................................................................................   Passed    0.38 sec
          Start 1000: guest_none_relocations_plain_windows
 997/1218 Test  #998: none_relocations ..........................................................................................................   Passed    0.38 sec
          Start 1001: guest_none_relocations_plain_macos
 972/1218 Test  #968: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.72 sec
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
frame-pointer leaf without other pushes 
```
