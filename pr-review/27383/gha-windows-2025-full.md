# #27383 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47083020700
head 77a7997993 merged into main 6bca7f558a as e878a115f4; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 915s, failed targets 0; run 1: 99% tests passed, 65 tests failed out of 7523; run 2: 99% tests passed, 65 tests failed out of 7523
failing on main too: none
new failures: public_headers public_headers_compile_0 public_headers_compile_1 public_headers_compile_10 public_headers_compile_11 public_headers_compile_12 public_headers_compile_13 public_headers_compile_14 public_headers_compile_15 public_headers_compile_16 public_headers_compile_17 public_headers_compile_18 public_headers_compile_19 public_headers_compile_2 public_headers_compile_20 public_headers_compile_21 public_headers_compile_22 public_headers_compile_23 public_headers_compile_24 public_headers_compile_25 public_headers_compile_26 public_headers_compile_27 public_headers_compile_28 public_headers_compile_29 public_headers_compile_3 public_headers_compile_30 public_headers_compile_31 public_headers_compile_32 public_headers_compile_33 public_headers_compile_34 public_headers_compile_35 public_headers_compile_36 public_headers_compile_37 public_headers_compile_38 public_headers_compile_39 public_headers_compile_4 public_headers_compile_40 public_headers_compile_41 public_headers_compile_42 public_headers_compile_43 public_headers_compile_44 public_headers_compile_45 public_headers_compile_46 public_headers_compile_47 public_headers_compile_48 public_headers_compile_49 public_headers_compile_5 public_headers_compile_50 public_headers_compile_51 public_headers_compile_52 public_headers_compile_53 public_headers_compile_54 public_headers_compile_55 public_headers_compile_56 public_headers_compile_57 public_headers_compile_58 public_headers_compile_59 public_headers_compile_6 public_headers_compile_60 public_headers_compile_61 public_headers_compile_62 public_headers_compile_63 public_headers_compile_7 public_headers_compile_8 public_headers_compile_9

## failure output
```
1/7523 Test  #970: public_headers ............................................................................................................***Failed    4.87 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 431, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 420, in main
    umbrellas, headers, count = audit()
                                ~~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 341, in audit
    raise RuntimeError("\n".join(errors))
RuntimeError: sceSystemTtsIsAccessibilityAvailable: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:8, core\libs\tests\GuestSystemTts.cpp:15
sceSystemTtsRepeat: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:14, core\libs\tests\GuestSystemTts.cpp:21
sceSystemTtsRegisterCallback: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:9, core\libs\tests\GuestSystemTts.cpp:16
sceSystemTtsWait: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:15, core\libs\tests\GuestSystemTts.cpp:22
sceSystemTtsSpeakRequest: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:10, core\libs\tests\GuestSystemTts.cpp:17
sceSystemTtsConvertText: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:12, core\libs\tests\GuestSystemTts.cpp:19
sceSystemTtsPauseResume: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:13, core\libs\tests\GuestSystemTts.cpp:20
sceSystemTtsUnregisterCallback: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:11, core\libs\tests\GuestSystemTts.cpp:18
sceSystemTtsCancel: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:7, core\libs\tests\GuestSystemTts.cpp:14

          Start 3286: agc_driver_pm4_replay
          Start 4055: agc_shader_replay_requests
          Start    1: shader_cache_file_read
          Start    2: request_serializer
   2/7523 Test #4055: agc_shader_replay_requests ................................................................................................   Passed    0.02 sec
          Start    3: shader_ir_use_rewrite
--
   1/7523 Test  #970: public_headers ............................................................................................................***Failed    4.62 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 431, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 420, in main
    umbrellas, headers, count = audit()
                                ~~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\libs\tests\test_public_headers.py", line 341, in audit
    raise RuntimeError("\n".join(errors))
RuntimeError: sceSystemTtsConvertText: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:12, core\libs\tests\GuestSystemTts.cpp:19
sceSystemTtsIsAccessibilityAvailable: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:8, core\libs\tests\GuestSystemTts.cpp:15
sceSystemTtsRepeat: expected exactly one header declaration; found 2: core\libs\prx\libSceSystemTts\include\Api.hpp:14, core\libs\tests\GuestSystemTts.cpp:21
 970/7523 Test  #971: public_headers_compile_0 ..................................................................................................***Not Run   0.00 sec
          Start  972: public_headers_compile_1
Failed test dependencies: public_headers
 971/7523 Test  #972: public_headers_compile_1 ..................................................................................................***Not Run   0.00 sec
          Start  973: public_headers_compile_2
Failed test dependencies: public_headers
 972/7523 Test  #973: public_headers_compile_2 ..................................................................................................***Not Run   0.00 sec
          Start  974: public_headers_compile_3
Failed test dependencies: public_headers
 973/7523 Test  #974: public_headers_compile_3 ..................................................................................................***Not Run   0.00 sec
          Start  975: public_headers_compile_4
Failed test dependencies: public_headers
 974/7523 Test  #975: public_headers_compile_4 ..................................................................................................***Not Run   0.00 sec
          Start  976: public_headers_compile_5
Failed test dependencies: public_headers
 975/7523 Test  #976: public_headers_compile_5 ..................................................................................................***Not Run   0.00 sec
          Start  977: public_headers_compile_6
Failed test dependencies: public_headers
 976/7523 Test  #977: public_headers_compile_6 ..................................................................................................***Not Run   0.00 sec
          Start  978: public_headers_compile_7
Failed test dependencies: public_headers
 977/7523 Test  #978: public_headers_compile_7 ..................................................................................................***Not Run   0.00 sec
          Start  979: public_headers_compile_8
Failed test dependencies: public_headers
 978/7523 Test  #979: public_headers_compile_8 ..................................................................................................***Not Run   0.00 sec
          Start  980: public_headers_compile_9
--
   2/7523 Test  #971: public_headers_compile_0 ..........................................................................................
```
