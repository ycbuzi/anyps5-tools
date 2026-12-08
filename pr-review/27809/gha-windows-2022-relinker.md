# #27809 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47942549656
head 7d403ce182 merged into main e8dd4e0d22 as af39f33bfd; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 303s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 1237; run 2: 99% tests passed, 1 tests failed out of 1237
failing on main too: none
new failures: executable_tls_relocations

## failure output
```
1088/1237 Test #1086: executable_tls_relocations ................................................................................................***Failed    1.61 sec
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

          Start 1092: linux_main_stack_entry
1089/1237 Test #1088: executable_export_attributes ..............................................................................................   Passed    0.85 sec
          Start 1093: linux_program_header_order
1090/1237 Test #1087: executable_export_bounds ..................................................................................................   Passed    1.46 sec
          Start 1094: linux_input_program_headers
1091/1237 Test #1092: linux_main_stack_entry ....................................................................................................   Passed    0.14 sec
          Start 1095: linux_empty_load_page
1092/1237 Test #1091: linux_fixed_base ..........................................................................................................   Passed    0.36 sec
          Start 1096: windows_gui
1093/1237 Test #1093: linux_program_header_order ................................................................................................   Passed    0.18 sec
          Start 1097: windows_working_directory
1094/1237 Test #1094: linux_input_program_headers ...............................................................................................   Passed    0.16 sec
          Start 1098: windows_runpath
1095/1237 Test #1095: linux_empty_load_page .....................................................................................................   Passed    0.16 sec
--
   1/1237 Test #1086: executable_tls_relocations ................................................................................................***Failed    1.41 sec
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

          Start  251: rebase_verify_shard_1
```
