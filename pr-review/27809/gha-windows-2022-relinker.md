# #27809 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47967658468
head 7d403ce182 merged into main 559774628b as 7d4a4dd35c; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 187s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 1239; run 2: 99% tests passed, 1 tests failed out of 1239
failing on main too: none
new failures: executable_tls_relocations

## failure output
```
1090/1239 Test #1088: executable_tls_relocations ................................................................................................***Failed    0.97 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_executable_tls_relocations.py", line 501, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start 1094: linux_main_stack_entry
1091/1239 Test #1090: executable_export_attributes ..............................................................................................   Passed    0.53 sec
          Start 1095: linux_program_header_order
1092/1239 Test #1094: linux_main_stack_entry ....................................................................................................   Passed    0.09 sec
          Start 1096: linux_input_program_headers
1093/1239 Test #1089: executable_export_bounds ..................................................................................................   Passed    0.88 sec
          Start 1097: linux_empty_load_page
1094/1239 Test #1093: linux_fixed_base ..........................................................................................................   Passed    0.23 sec
          Start 1098: windows_gui
1095/1239 Test #1096: linux_input_program_headers ...............................................................................................   Passed    0.10 sec
          Start 1099: windows_working_directory
1096/1239 Test #1095: linux_program_header_order ................................................................................................   Passed    0.11 sec
          Start 1100: windows_runpath
1097/1239 Test #1097: linux_empty_load_page .....................................................................................................   Passed    0.10 sec
--
   1/1239 Test #1088: executable_tls_relocations ................................................................................................***Failed    0.93 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_executable_tls_relocations.py", line 501, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_executable_tls_relocations.py", line 300, in main
    value = struct.unpack("<q", macho_bytes_at(output.read_bytes(), 0x140010000 + 0x1000, 8))[0]
                                ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_executable_tls_relocations.py", line 140, in macho_bytes_at
    raise AssertionError(f"unmapped address {address:#x}")
AssertionError: unmapped address 0x140011000

          Start  921: frame_replay_compare
```
