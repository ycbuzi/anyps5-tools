# #12910 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47523352264
head 1372b5ece4 merged into main 39c6857a2c as e7127b87d6; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
70 of 1168 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 96s
build rc 1 in 92s, failed targets 1; run 1: 99% tests passed, 5 tests failed out of 1168; run 2: rerun of run 1 failures: 0% tests passed, 5 tests failed out of 5
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: function_symbol_roots_rejected leb128_bounds unwind_record_bounds

## build errors
```
FAILED: [code=1] core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o 
ccache /usr/bin/g++ -DAPS5_ENABLE_TIMING_LOG=0 -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/domain/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/elfpatcher/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/codegen/include -I/home/runner/work/AnyPS5/AnyPS5/core/relinker/io/include -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=/home/runner/work/AnyPS5/AnyPS5/= -MD -MT core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o -MF core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o.d -o core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.o -c /home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp
/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp: In function ‘int main()’:
/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:1137:35: error: redeclaration of ‘std::vector<unsigned char> validLsdaBytes’
 1137 |         std::vector<std::uint8_t> validLsdaBytes(0x400, 0);
      |                                   ^~~~~~~~~~~~~~
/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:523:14: note: ‘std::vector<unsigned char> validLsdaBytes’ previously declared here
  523 |         auto validLsdaBytes = Fixture();
      |              ^~~~~~~~~~~~~~
```

## failure output
```
938/1168 Test  #935: amd64_only_converter ......................................................................................................***Exception: SegFault  0.43 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  942: executable_module_imports_rejected
 939/1168 Test  #941: executable_module_imports_unnamed .........................................................................................   Passed    0.13 sec
          Start  943: windows_fixed_base
 940/1168 Test  #943: windows_fixed_base ........................................................................................................   Passed    0.14 sec
          Start  944: linux_gnu_segments
 941/1168 Test  #940: executable_module_imports_resolved ........................................................................................   Passed    0.31 sec
          Start  945: linux_tls_alignment
 942/1168 Test  #944: linux_gnu_segments ........................................................................................................   Passed    0.08 sec
          Start  946: elf_offsets
 943/1168 Test  #945: linux_tls_alignment .......................................................................................................   Passed    0.09 sec
          Start  947: conversion_diagnostics
 944/1168 Test  #942: executable_module_imports_rejected ........................................................................................   Passed    0.33 sec
          Start  948: dynamic_segment
 945/1168 Test  #946: elf_offsets ...............................................................................................................   Passed    0.09 sec
          Start  949: rela_size
 946/1168 Test  #947: conversion_diagnostics ....................................................................................................   Passed    0.16 sec
          Start  950: none_relocations
 947/1168 Test  #949: rela_size .................................................................................................................   Passed    0.21 sec
          Start  951: guest_none_relocations_plain_linux
 948/1168 Test  #948: dynamic_segment ...........................................................................................................   Passed    0.30 sec
          Start  952: guest_none_relocations_plain_windows
 949/1168 Test  #951: guest_none_relocations_plain_linux ........................................................................................   Passed    0.16 sec
          Start  953: guest_none_relocations_plain_macos
 975/1168 Test  #974: function_symbol_roots_rejected ............................................................................................***Failed    0.15 sec
Traceback (most recent call last):
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_function_symbol_roots.py", line 363, in <module>
    main()
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_function_symbol_roots.py", line 356, in main
    rejected_cases(relinker, work)
  File "/home/runner/work/AnyPS5/AnyPS5/core/relinker/relinker/tests/test_function_symbol_roots.py", line 339, in rejected_cases
    assert run.returncode == 2 and diagnostic in run.stderr, (name, target, run.returncode, run.stderr)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: ('oversized-fde', 'windows', 2, 'FAIL: Strict filter: FDE function range outside text segment (offset 0x910)\nInput: /home/runner/work/AnyPS5/AnyPS5/build/core/relinker/test-temp/anyps5-function-symbol-roots-wfmriui9/oversized-fde-windows-roots/input.elf\n')

          Start  979: tls_function_coverage_alu_execution
 976/1168 Test  #978: tls_function_coverage_displacement_bounds .................................................................................   Passed    0.11 sec
          Start  980: tls_function_coverage_register_address_loads
 977/1168 Test  #977: tls_function_coverage_register_loads ......................................................................................   Passed    0.46 sec
          Start  981: tls_function_coverage_moved_branch
 978/1168 Test  #975: tls_function_coverage_metadata ............................................................................................   Passed    0.61 sec
          Start  982: tls_function_coverage_rejected
 979/1168 Test  #981: tls_function_coverage_moved_branch ........................................................................................   Passed    0.16 sec
          Start  983: tls_function_coverage_displacement_r0
 980/1168 Test  #979: tls_function_coverage_alu_execution .......................................................................................   Passed    0.65 sec
          Start  984: tls_function_coverage_displacement_r1
 981/1168 Test  #982: tls_function_coverage_rejected ............................................................................................   Passed    0.11 sec
          Start  985: tls_function_coverage_displacement_r2
 982/1168 Test  #983: tls_function_coverage_displacement_r0 .....................................................................................   Passed    0.38 sec
          Start  986: tls_function_coverage_displacement_r3
1148/1168 Test #1151: leb128_bounds .............................................................................................................***Failed    0.02 sec
FAIL: Assertion failed

          Start 1152: windows_icon_resource
1149/1168 Test #1152: windows_icon_resource .....................................................................................................   Passed    0.03 sec
          Start 1153: windows_trampoline_builder
1150/1168 Test #1153: windows_trampoline_builder ................................................................................................   Passed    0.02 sec
          Start 1154: entry_stub
1151/1168 Test #1154: 
```
