# #29548 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47817885303
head e77fa0404e merged into main 65164012bc as e88bc95d9c; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 307s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 1234; run 2: 99% tests passed, 1 tests failed out of 1234
failing on main too: none
new failures: reloc_table_bounds

## failure output
```
1226/1234 Test #1229: reloc_table_bounds ........................................................................................................***Failed    0.04 sec
reloc_table_bounds_tests: Relinker rejected an empty DT_OS_RELA table in the file for --windows:
Converting input.elf


Instruction conversion | input.elf      |   0%
Instruction conversion | input.elf      | 100%
Intel conversion: 0 in place, 0 stubs, 0 kept
System: Windows; unused-filter=0


Instruction scan       | input.elf      |   0%
Instruction scan       | input.elf      | 100%

Syscall scan           | input.elf      | 100%

Import analysis
NID input: 0 references
Unused NID filtering: disabled; filtered=0
NID total: 0 -> 0; filtered=0


Output image           | input.elf      |   0%
FAIL: Code analysis: invalid SCE table (offset 0x4700)
Input: D:\a\AnyPS5\AnyPS5\build\core\relinker\test-temp\anyps5-relinker-3116048222\input.elf


          Start 1230: macos_guest_weak_exports
1227/1234 Test #1222: control_flow_graph ........................................................................................................   Passed    0.28 sec
          Start 1231: macos_executable_exports
1228/1234 Test #1230: macos_guest_weak_exports ..................................................................................................   Passed    0.19 sec
          Start 1232: macos_guest_weak_imports
--
   1/1234 Test #1229: reloc_table_bounds ........................................................................................................***Failed    0.03 sec
reloc_table_bounds_tests: Relinker rejected an empty DT_OS_RELA table in the file for --windows:
Converting input.elf


Instruction conversion | input.elf      |   0%
Instruction conversion | input.elf      | 100%
Intel conversion: 0 in place, 0 stubs, 0 kept
System: Windows; unused-filter=0


Instruction scan       | input.elf      |   0%
Instruction scan       | input.elf      | 100%

Syscall scan           | input.elf      | 100%

Import analysis
NID input: 0 references
```
