# #27809 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47942549656
head 7d403ce182 merged into main e8dd4e0d22 as d3d4acea6b; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1213 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 112s
build rc 0 in 113s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 1213; run 2: rerun of run 1 failures: 0% tests passed, 3 tests failed out of 3
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: executable_tls_relocations

## failure output
```
979/1213 Test  #978: amd64_only_converter ......................................................................................................***Exception: SegFault  0.40 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  983: executable_module_imports_resolved
 980/1213 Test  #982: windows_executable_exports ................................................................................................   Passed    0.10 sec
          Start  984: executable_module_imports_unnamed
 981/1213 Test  #977: linux_load_pages ..........................................................................................................   Passed    0.47 sec
          Start  985: executable_module_imports_rejected
 982/1213 Test  #984: executable_module_imports_unnamed .........................................................................................   Passed    0.15 sec
          Start  986: windows_fixed_base
 983/1213 Test  #986: windows_fixed_base ........................................................................................................   Passed    0.09 sec
          Start  987: linux_gnu_segments
 984/1213 Test  #983: executable_module_imports_resolved ........................................................................................   Passed    0.28 sec
          Start  988: linux_tls_alignment
 985/1213 Test  #985: executable_module_imports_rejected ........................................................................................   Passed    0.27 sec
          Start  989: elf_offsets
 986/1213 Test  #988: linux_tls_alignment .......................................................................................................   Passed    0.09 sec
          Start  990: conversion_diagnostics
 987/1213 Test  #989: elf_offsets ...............................................................................................................   Passed    0.10 sec
          Start  991: dynamic_segment
 988/1213 Test  #987: linux_gnu_segments ........................................................................................................   Passed    0.18 sec
          Start  992: rela_size
 989/1213 Test  #990: conversion_diagnostics ....................................................................................................   Passed    0.16 sec
          Start  993: none_relocations
 990/1213 Test  #992: rela_size .................................................................................................................   Passed    0.22 sec
          Start  994: guest_none_relocations_plain_linux
1069/1213 Test #1063: executable_tls_relocations ................................................................................................***Failed    0.41 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 501, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start 1073: windows_gui
1070/1213 Test #1070: linux_program_header_order ................................................................................................   Passed    0.06 sec
          Start 1074: windows_working_directory
1071/1213 Test #1071: linux_input_program_headers ...............................................................................................   Passed    0.07 sec
          Start 1075: windows_runpath
1072/1213 Test #1072: linux_empty_load_page .....................................................................................................   Passed    0.06 sec
          Start 1076: windows_trace_imports
1073/1213 Test #1073: windows_gui ...............................................................................................................   Passed    0.04 sec
          Start 1077: linux_trace_imports
1074/1213 Test #1074: windows_working_directory .................................................................................................   Passed    0.05 sec
          Start 1078: macos_trace_imports
1075/1213 Test #1076: windows_trace_imports .....................................................................................................   Passed    0.07 sec
          Start 1079: windows_address_space
1076/1213 Test #1075: windows_runpath ...........................................................................................................   Passed    0.09 sec
          Start 1080: windows_tls_thread_pointer
 967/1213 Test  #963: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.49 sec
frameless leaf spilling 0x10 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (47 steps); framed 0x19998 under the clobber (52 steps)
leaf reaching 0x28 below rsp: unframed 0x33330 alone and 0x8787878787878778 under the clobber (56 steps); framed 0x33330 under the clobber (61 steps)
leaf reading its saved rbx at +0x10 moved in place: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (46 steps); framed 0x2aaa8 under the clobber (51 steps)
leaf taking the address of a slot 0x20 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (48 steps); framed 0x19998 under the clobber (53 steps)
inflate_fast-shaped leaf allocating 0x40 after six pushes: unframed 0x11110 alone and 0x9696969696976360 under the clobber (46 steps); framed 0x11
```
