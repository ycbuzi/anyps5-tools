# #29693 on windows-2022 (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48007899020
head 96c9f7c199 merged into main e3a4c23a86 as bcffb769ea; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 33s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 1240; run 2: 99% tests passed, 1 tests failed out of 1240
failing on main too: none
new failures: check_compile_test_a_symlinked_source_uses_its_own_include_directory

## failure output
```
825/1240 Test  #825: check_compile_test_a_symlinked_source_uses_its_own_include_directory ......................................................***Failed    0.82 sec
F
======================================================================
FAIL: test_a_symlinked_source_uses_its_own_include_directory (__main__.CheckCompilePathSelectionTests.test_a_symlinked_source_uses_its_own_include_directory) (operand='C:\\Users\\runneradmin\\AppData\\Local\\Temp\\tmp0o0ng43i\\overlay\\unit.c')
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_check_compile.py", line 398, in test_a_symlinked_source_uses_its_own_include_directory
    self.assertEqual(result.returncode, 0, result.stdout + result.stderr)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 1 != 0 : C:/Users/runneradmin/AppData/Local/Temp/tmp0o0ng43i/src/unit.c:1:10: fatal error: local.h: No such file or directory
    1 | #include "local.h"
      |          ^~~~~~~~~
compilation terminated.
1 of 1 translation units did not compile


----------------------------------------------------------------------
Ran 1 test in 0.544s

FAILED (failures=1)

          Start  829: check_compile_test_a_new_untracked_translation_unit_is_checked
 826/1240 Test  #828: check_compile_test_syntax_arguments_does_not_call_path_resolve_on_the_source ..............................................   Passed    0.42 sec
          Start  830: check_compile_test_a_missing_build_directory_is_rejected
 827/1240 Test  #826: check_compile_test_symbolic_link_loops_are_reported_without_a_traceback ...................................................   Passed    1.07 sec
          Start  831: check_compile_test_the_changed_translation_units_are_taken_from_the_base
--
   1/1240 Test  #825: check_compile_test_a_symlinked_source_uses_its_own_include_directory ......................................................***Failed    0.81 sec
F
======================================================================
FAIL: test_a_symlinked_source_uses_its_own_include_directory (__main__.CheckCompilePathSelectionTests.test_a_symlinked_source_uses_its_own_include_directory) (operand='C:\\Users\\runneradmin\\AppData\\Local\\Temp\\tmpu2vh658a\\overlay\\unit.c')
----------------------------------------------------------------------
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\tools\tests\test_check_compile.py", line 398, in test_a_symlinked_source_uses_its_own_include_directory
    self.assertEqual(result.returncode, 0, result.stdout + result.stderr)
    ~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: 1 != 0 : C:/Users/runneradmin/AppData/Local/Temp/tmpu2vh658a/src/unit.c:1:10: fatal error: local.h: No such file or directory
    1 | #include "local.h"
      |          ^~~~~~~~~
compilation terminated.
```
