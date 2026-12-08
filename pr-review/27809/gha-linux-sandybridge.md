# #27809 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47967658468
head 7d403ce182 merged into main 559774628b as c79b0d6872; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1215 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 116s
build rc 0 in 27s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 1215; run 2: rerun of run 1 failures: 0% tests passed, 3 tests failed out of 3
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: executable_tls_relocations

## failure output
```
983/1215 Test  #980: amd64_only_converter ......................................................................................................***Exception: SegFault  0.40 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  987: executable_module_imports_rejected
 984/1215 Test  #986: executable_module_imports_unnamed .........................................................................................   Passed    0.16 sec
          Start  988: windows_fixed_base
 985/1215 Test  #985: executable_module_imports_resolved ........................................................................................   Passed    0.29 sec
          Start  989: linux_gnu_segments
 986/1215 Test  #988: windows_fixed_base ........................................................................................................   Passed    0.11 sec
          Start  990: linux_tls_alignment
 987/1215 Test  #987: executable_module_imports_rejected ........................................................................................   Passed    0.29 sec
          Start  991: elf_offsets
 988/1215 Test  #990: linux_tls_alignment .......................................................................................................   Passed    0.11 sec
          Start  992: conversion_diagnostics
 989/1215 Test  #991: elf_offsets ...............................................................................................................   Passed    0.14 sec
          Start  993: dynamic_segment
 990/1215 Test  #989: linux_gnu_segments ........................................................................................................   Passed    0.26 sec
          Start  994: rela_size
 991/1215 Test  #992: conversion_diagnostics ....................................................................................................   Passed    0.20 sec
          Start  995: none_relocations
 992/1215 Test  #994: rela_size .................................................................................................................   Passed    0.25 sec
          Start  996: guest_none_relocations_plain_linux
 993/1215 Test  #993: dynamic_segment ...........................................................................................................   Passed    0.36 sec
          Start  997: guest_none_relocations_plain_windows
 994/1215 Test  #997: guest_none_relocations_plain_windows ......................................................................................   Passed    0.09 sec
          Start  998: guest_none_relocations_plain_macos
1070/1215 Test #1065: executable_tls_relocations ................................................................................................***Failed    0.40 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 501, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start 1074: linux_empty_load_page
1071/1215 Test #1070: linux_fixed_base ..........................................................................................................   Passed    0.10 sec
          Start 1075: windows_gui
1072/1215 Test #1072: linux_program_header_order ................................................................................................   Passed    0.07 sec
          Start 1076: windows_working_directory
1073/1215 Test #1075: windows_gui ...............................................................................................................   Passed    0.04 sec
          Start 1077: windows_runpath
1074/1215 Test #1074: linux_empty_load_page .....................................................................................................   Passed    0.06 sec
          Start 1078: windows_trace_imports
1075/1215 Test #1073: linux_input_program_headers ...............................................................................................   Passed    0.07 sec
          Start 1079: linux_trace_imports
1076/1215 Test #1076: windows_working_directory .................................................................................................   Passed    0.06 sec
          Start 1080: macos_trace_imports
1077/1215 Test #1078: windows_trace_imports .....................................................................................................   Passed    0.07 sec
          Start 1081: windows_address_space
 968/1215 Test  #965: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.51 sec
frameless leaf spilling 0x10 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (47 steps); framed 0x19998 under the clobber (52 steps)
leaf reaching 0x28 below rsp: unframed 0x33330 alone and 0x8787878787878778 under the clobber (56 steps); framed 0x33330 under the clobber (61 steps)
leaf reading its saved rbx at +0x10 moved in place: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (46 steps); framed 0x2aaa8 under the clobber (51 steps)
leaf taking the address of a slot 0x20 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (48 steps); framed 0x19998 under the clobber (53 steps)
inflate_fast-shaped leaf allocating 0x40 after six pushes: unframed 0x11110 alone and 0x9696969696976360 under the clobber (46 steps); framed 0x1111
```
