# #26846 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45517695820
head 0313889559 merged into main fc54d18d8d as 98907d9a08; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 1 in 1028s, failed targets 3; run 1: 99% tests passed, 28 tests failed out of 6958; run 2: 99% tests passed, 27 tests failed out of 6958
failing on main too: guest_icu_utf_conversions video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_freetype_memory_allocation guest_freetype_memory_allocation_nid guest_freetype_memory_record guest_freetype_memory_record_nid guest_freetype_module_properties guest_freetype_module_properties_nid guest_freetype_postscript_info guest_freetype_postscript_info_nid guest_freetype_postscript_private guest_freetype_postscript_private_nid guest_freetype_stroker_outputs guest_freetype_stroker_outputs_nid guest_legacy_freetype_metadata guest_legacy_freetype_metadata_nid guest_libressl3_ecdsa_sig guest_libressl3_rsa_getters guest_libressl_protocol guest_libressl_protocol_nid guest_system_logger net_ipv6only_patched net_reuseport_patched patched_libraries system_logger windows_import_identity
failed in one of the two runs only (not counted): guest_cpu_time_clocks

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
[7880/12293] Building CXX object core/libs/prx/libSceUlt/CMakeFiles/guest_ult_queue_copy_failure_tests.dir/src/ReaderWriterLock.cpp.obj
[7881/12293] Building CXX object core/libs/prx/libSceUlt/CMakeFiles/guest_ult_thread_lifecycle_tests.dir/__/__/tests/UltThreadLifecycle.cpp.obj
[7882/12293] Building CXX object core/libs/prx/libSceUlt/CMakeFiles/guest_ult_thread_lifecycle_tests.dir/src/ReaderWriterLock.cpp.obj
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
6193/6958 Test #6206: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.76 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff7359d18e0 arg=0000000000000000 self=000000000106f770
FATAL: abort() (SIGABRT) on thread 5924
    #0 0x00007ffb45ce1dd8 libc.prx+0x41dd8
  stack return address candidates:
    [rsp+0x8] 0x00007ffb45ce1fe5 libc.prx+0x41fe5
    [rsp+0x28] 0x00007ffb6949402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb6904bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffb6904cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7359d38d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffb6baf2550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff7359d176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff7359d1da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff7359d13ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff7359d1080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffb6b234f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffb6bb1edcb ntdll.dll+0x7edcb
  all threads:
  thread 4404 '': rip 0x00007ffb6bb43ec4 ntdll.dll+0xa3ec4 rsp 0x000000000141f708 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffb6baab77f ntdll.dll+0xb77f
      0x00007ffb6b234f80 KERNEL32.DLL+0x14f80
      0x00007ffb6bb1edcb ntdll.dll+0x7edcb
  thread 4792 '': rip 0x00007ffb6bb43ec4 ntdll.dll+0xa3ec4 rsp 0x000000000161f4f8 rbp 0x0000000000000000
--
  29/6958 Test #6206: guest_cpu_time_clocks .....................................................................................................   Passed    0.96 sec
          Start 2728: agc_graphics_profile_draw
  30/6958 Test #4294: guest_icu_utf_conversions .................................................................................................***Timeout  10.08 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none

          Start 2739: agc_driver_graphics
  31/6958 Test #2728: agc_graphics_profile_draw .................................................................................................   Passed   41.70 sec
          Start  223: test_registration
  32/6958 Test #2739: agc_driver_graphics .......................................................................................................   Passed   41.49 sec
          Start  235: rebase_verify_shard_2
  33/6958 Test  #223: test_registration .........................................................................................................   Passed   24.24 sec
          Start  233: rebase_verify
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
  13/6958 Test #4131: guest_freetype_memory_allocation ...................................................
```
