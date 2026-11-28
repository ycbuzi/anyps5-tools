# #26846 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45517695820
head 0313889559 merged into main fc54d18d8d as 06662868f0; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 1 in 700s, failed targets 3; run 1: 99% tests passed, 24 tests failed out of 6958; run 2: 99% tests passed, 24 tests failed out of 6958
failing on main too: none
new failures: guest_freetype_memory_allocation guest_freetype_memory_allocation_nid guest_freetype_memory_record guest_freetype_memory_record_nid guest_freetype_module_properties guest_freetype_module_properties_nid guest_freetype_postscript_info guest_freetype_postscript_info_nid guest_freetype_postscript_private guest_freetype_postscript_private_nid guest_freetype_stroker_outputs guest_freetype_stroker_outputs_nid guest_legacy_freetype_metadata guest_legacy_freetype_metadata_nid guest_libressl3_ecdsa_sig guest_libressl3_rsa_getters guest_libressl_protocol guest_libressl_protocol_nid guest_system_logger net_ipv6only_patched net_reuseport_patched patched_libraries system_logger windows_import_identity

## build errors
```
FAILED: [code=1] core/libs/prx/libSceSystemLogger/CMakeFiles/libSceSystemLogger.dir/Export.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DlibSceSystemLogger_EXPORTS -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -include D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/HostStandardStreams.hpp -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceSystemLogger/CMakeFiles/libSceSystemLogger.dir/Export.cpp.obj -MF core\libs\prx\libSceSystemLogger\CMakeFiles\libSceSystemLogger.dir\Export.cpp.obj.d -o core/libs/prx/libSceSystemLogger/CMakeFiles/libSceSystemLogger.dir/Export.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp: In function 'int sceSystemLoggerInitialize()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp:191:26: error: 'loggerMutex' was not declared in this scope
  191 |     std::lock_guard lock(loggerMutex);
      |                          ^~~~~~~~~~~
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp:192:9: error: 'loggerInitialized' was not declared in this scope
  192 |     if (loggerInitialized) return SCE_SYSTEM_LOGGER_ERROR_ALREADY_INITIALIZED;
      |         ^~~~~~~~~~~~~~~~~
--
FAILED: [code=1] core/libs/prx/libSceSystemLogger/CMakeFiles/system_logger_tests.dir/tests/SystemLogger.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceSystemLogger/CMakeFiles/system_logger_tests.dir/tests/SystemLogger.cpp.obj -MF core\libs\prx\libSceSystemLogger\CMakeFiles\system_logger_tests.dir\tests\SystemLogger.cpp.obj.d -o core/libs/prx/libSceSystemLogger/CMakeFiles/system_logger_tests.dir/tests/SystemLogger.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/tests/SystemLogger.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/tests/SystemLogger.cpp:13:10: fatal error: type: No such file or directory
   13 | #include <type>
      |          ^~~~~~
compilation terminated.
[7868/12293] Building CXX object core/libs/prx/libSceSystemService/CMakeFiles/guest_system_service_accessibility_zoom_lock_tests.dir/__/__/tests/GuestSystemServiceAccessibilityZoomLock.cpp.obj
[7869/12293] Building CXX object core/libs/prx/libSceSystemService/CMakeFiles/guest_system_service_free_size_tests.dir/__/__/tests/GuestSystemServiceFreeSize.cpp.obj
[7870/12293] Building CXX object core/libs/prx/libSceSystemService/CMakeFiles/guest_system_service_notice_screen_skip_flag_tests.dir/__/__/tests/GuestSystemServiceNoticeScreenSkipFlag.cpp.obj
--
FAILED: [code=1] core/libs/prx/libSceSystemLogger/CMakeFiles/libSceSystemLogger.dir/Export.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DlibSceSystemLogger_EXPORTS -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -include D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/HostStandardStreams.hpp -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceSystemLogger/CMakeFiles/libSceSystemLogger.dir/Export.cpp.obj -MF core\libs\prx\libSceSystemLogger\CMakeFiles\libSceSystemLogger.dir\Export.cpp.obj.d -o core/libs/prx/libSceSystemLogger/CMakeFiles/libSceSystemLogger.dir/Export.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp: In function 'int sceSystemLoggerInitialize()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp:191:26: error: 'loggerMutex' was not declared in this scope
  191 |     std::lock_guard lock(loggerMutex);
      |                          ^~~~~~~~~~~
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSystemLogger/Export.cpp:192:9: error: 'loggerInitialized' was not declared in this scope
  192 |     if (loggerInitialized) return SCE_SYSTEM_LOGGER_ERROR_ALREADY_INITIALIZED;
      |         ^~~~~~~~~~~~~~~~~
```

## failure output
```
4116/6958 Test #4131: guest_freetype_memory_allocation ..........................................................................................***Not Run   0.00 sec
          Start 4132: guest_freetype_memory_allocation_nid
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/RelWithDebInfo/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/RelWithDebInfo/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Deployment/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Deployment/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Development/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Development/guest_freetype_memory_allocation_tests.exe.exe
Unable to find executable: D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
4117/6958 Test #4132: guest_freetype_memory_allocation_nid ......................................................................................***Not Run   0.00 sec
          Start 4133: guest_freetype_stroker_outputs
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_stroker_outputs_tests.exe
--
  13/6958 Test #4131: guest_freetype_memory_allocation ..........................................................................................***Not Run   0.00 sec
          Start 4132: guest_freetype_memory_allocation_nid
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/RelWithDebInfo/guest_freetype_memory_allocation_tests.exe
4117/6958 Test #4132: guest_freetype_memory_allocation_nid ......................................................................................***Not Run   0.00 sec
          Start 4133: guest_freetype_stroker_outputs
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/RelWithDebInfo/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/RelWithDebInfo/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Deployment/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Deployment/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Development/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Development/guest_freetype_stroker_outputs_tests.exe.exe
Unable to find executable: D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
4118/6958 Test #4133: guest_freetype_stroker_outputs ............................................................................................***Not Run   0.00 sec
          Start 4134: guest_freetype_stroker_outputs_nid
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_stroker_outputs_tests.exe
--
  14/6958 Test #4132: guest_freetype_memory_allocation_nid ..........
```
