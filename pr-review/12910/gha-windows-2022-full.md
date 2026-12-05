# #12910 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47523352264
head 1372b5ece4 merged into main 39c6857a2c as 635ce03548; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 1 in 447s, failed targets 1; run 1: 99% tests passed, 6 tests failed out of 7695; run 2: 99% tests passed, 5 tests failed out of 7695
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: function_symbol_roots_rejected leb128_bounds unwind_record_bounds
failed in one of the two runs only (not counted): guest_kernel_sys_ksem

## build errors
```
FAILED: [code=1] core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/relinker/domain/include -ID:/a/AnyPS5/AnyPS5/core/relinker/relinker/include -ID:/a/AnyPS5/AnyPS5/core/relinker/elfpatcher/include -ID:/a/AnyPS5/AnyPS5/core/relinker/codegen/include -ID:/a/AnyPS5/AnyPS5/core/relinker/io/include -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fzero-init-padding-bits=all -MD -MT core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.obj -MF core\relinker\CMakeFiles\unwind_record_bounds_tests.dir\relinker\tests\UnwindRecordBoundsTests.cpp.obj.d -o core/relinker/CMakeFiles/unwind_record_bounds_tests.dir/relinker/tests/UnwindRecordBoundsTests.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp
D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:1137:35: error: redeclaration of 'std::vector<unsigned char> validLsdaBytes'
 1137 |         std::vector<std::uint8_t> validLsdaBytes(0x400, 0);
      |                                   ^~~~~~~~~~~~~~
D:/a/AnyPS5/AnyPS5/core/relinker/relinker/tests/UnwindRecordBoundsTests.cpp:523:14: note: 'std::vector<unsigned char> validLsdaBytes' previously declared here
  523 |         auto validLsdaBytes = Fixture();
      |              ^~~~~~~~~~~~~~
```

## failure output
```
7465/7695 Test #7499: function_symbol_roots_rejected ............................................................................................***Failed    0.35 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 363, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 356, in main
    rejected_cases(relinker, work)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 339, in rejected_cases
    assert run.returncode == 2 and diagnostic in run.stderr, (name, target, run.returncode, run.stderr)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: ('oversized-fde', 'windows', 2, 'FAIL: Strict filter: FDE function range outside text segment (offset 0x910)\nInput: D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-function-symbol-roots-8_6igpwm\\oversized-fde-windows-roots\\input.elf\n')

          Start 7500: tls_function_coverage_metadata
7466/7695 Test #7497: function_symbol_roots_executable ..........................................................................................   Passed    0.44 sec
          Start 7501: tls_function_coverage_padding
7467/7695 Test #7498: function_symbol_roots_module ..............................................................................................   Passed    0.51 sec
          Start 7502: tls_function_coverage_register_loads
7468/7695 Test #7501: tls_function_coverage_padding .............................................................................................   Passed    0.14 sec
          Start 7503: tls_function_coverage_displacement_bounds
7469/7695 Test #7503: tls_function_coverage_displacement_bounds .................................................................................   Passed    0.27 sec
          Start 7504: tls_function_coverage_alu_execution
7470/7695 Test #7502: tls_function_coverage_register_loads ......................................................................................   Passed    0.49 sec
          Start 7505: tls_function_coverage_register_address_loads
7471/7695 Test #7500: tls_function_coverage_metadata ............................................................................................   Passed    0.70 sec
          Start 7506: tls_function_coverage_moved_branch
--
   4/7695 Test #7499: function_symbol_roots_rejected ............................................................................................***Failed    0.33 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 363, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 356, in main
    rejected_cases(relinker, work)
    ~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_function_symbol_roots.py", line 339, in rejected_cases
    assert run.returncode == 2 and diagnostic in run.stderr, (name, target, run.returncode, run.stderr)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: ('oversized-fde', 'windows', 2, 'FAIL: Strict filter: FDE function range outside text segment (offset 0x910)\nInput: D:\\a\\AnyPS5\\AnyPS5\\build\\core\\relinker\\test-temp\\anyps5-function-symbol-roots-9wub8uup\\oversized-fde-windows-roots\\input.elf\n')

1170/7695 Test #1157: guest_kernel_sys_ksem .....................................................................................................***Failed    6.25 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU INTEL(R) XEON(R) PLATINUM 8573C: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
check failed at line 193

          Start 1172: test_thread_local_destructors
1171/7695 Test #1153: guest_rudp_poll ...........................................................................................................   Passed    7.86 sec
          Start 1173: test_thread_local_destructors_shard_1
1172/7695 Test #1170: host_thread_mxcsr .........................................................................................................   Passed    9.63 sec
          Start 1174: test_thread_local_destructors_shard_2
1173/7695 Test #1171: prx_thread_local_destructors ..............................................................................................   Passed   17.49 sec
          Start 1175: test_thread_local_destructors_shard_3
1174/7695 Test #1174: test_thread_local_destructors_shard_2 .....................................................................................   Passed    7.89 sec
          Start 1176: thread_local_destructors_unusable_nm
1175/7695 Test #1176: thread_local_destructors_unusable_nm ......................................................................................   Passed    0.04 sec
          Start 1177: guest_np_cpp_web_api_catalog_leaderboards
1176/7695 Test #1173: test_thread_local_destructors_shard_1 .....................................................................................   Passed   12.26 sec
          Start 1178: guest_np_cpp_web_api_intrusive_ptr
1177/7695 Test #1177: guest_np_cpp_web_api_catalog_leaderboards .................................................................................   Passed    0.19 sec
          Start 1179: guest_np_cpp_web_api_friends
1178/7695 Test #1172: test_thread_local_destructors .............................................................................................   Passed   13.66 sec
          Start 1180: g
```
