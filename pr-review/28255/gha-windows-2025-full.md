# #28255 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46271466463
head e15a5cdfe0 merged into main 6b222c7ccd as 5eff53d2c0; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 1 in 1427s, failed targets 1; run 1: 99% tests passed, 2 tests failed out of 7460; run 2: 99% tests passed, 2 tests failed out of 7460
failing on main too: none
new failures: guest_kernel_stack_protect guest_pthread_start

## build errors
```
FAILED: [code=1] core/libs/prx/libkernel/CMakeFiles/guest_pthread_start_tests.dir/__/__/tests/PthreadStart.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libkernel/CMakeFiles/guest_pthread_start_tests.dir/__/__/tests/PthreadStart.cpp.obj -MF core\libs\prx\libkernel\CMakeFiles\guest_pthread_start_tests.dir\__\__\tests\PthreadStart.cpp.obj.d -o core/libs/prx/libkernel/CMakeFiles/guest_pthread_start_tests.dir/__/__/tests/PthreadStart.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/tests/PthreadStart.cpp
D:/a/AnyPS5/AnyPS5/core/libs/tests/PthreadStart.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/libs/tests/PthreadStart.cpp:116:45: error: 'SCE_OK' was not declared in this scope; did you mean 'SEC_E_OK'?
  116 |         if (workerStackSeenInDtor.load() != SCE_OK)
      |                                             ^~~~~~
      |                                             SEC_E_OK
[8656/12884] Building CXX object core/libs/prx/libkernel/CMakeFiles/guest_low_address_memory_tests.dir/__/__/tests/GuestLowAddressMemory.cpp.obj
[8657/12884] Building CXX object core/libs/prx/libkernel/CMakeFiles/guest_mprotect_unmapped_tests.dir/__/__/tests/GuestMprotectUnmapped.cpp.obj
```

## failure output
```
6620/7460 Test #6639: guest_kernel_stack_protect ................................................................................................Exit code 0xc0000409***Exception:   0.43 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 558 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7b0d03cd0 arg=0000000000e1fbcf self=0000000200000020
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7b0d04410 arg=0000000000e1faa0 self=00000002000001e0
GuestKernelStackProtect failed at line 298
FATAL: abort() (SIGABRT) on thread 8084
    #0 0x00007ffd323c1f18 libc.prx+0x41f18
    #1 0x00007ffd325b05c1 libc.prx+0x2305c1
    #2 0x000000fc003ff4f0
  stack return address candidates:
    [rsp+0x8] 0x00007ffd323c2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd323c2110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffd4b8e19a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffd4b8c4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff7b0d01dcc guest_kernel_stack_protect_tests.exe+0x1dcc
    [rsp+0x168] 0x00007ff7b0d01d30 guest_kernel_stack_protect_tests.exe+0x1d30
    [rsp+0x178] 0x00007ffd321d6699 libkernel.prx+0x96699
    [rsp+0x1b8] 0x00007ff7b0d044ba guest_kernel_stack_protect_tests.exe+0x44ba
    [rsp+0x2a8] 0x00007ffd321cdd44 libkernel.prx+0x8dd44
    [rsp+0x3e8] 0x00007ffd321d5b09 libkernel.prx+0x95b09
    [rsp+0x418] 0x00007ff7b0d04410 guest_kernel_stack_protect_tests.exe+0x4410
    [rsp+0x460] 0x00007ff7b0d04410 guest_kernel_stack_protect_tests.exe+0x4410
    [rsp+0x4b0] 0x00007ffd322867d0 libkernel.prx+0x1467d0
    [rsp+0x4d0] 0x00007ffd32286c20 libkernel.prx+0x146c20
    [rsp+0x4d8] 0x00007ffd32286c60 libkernel.prx+0x146c60
--
   2/7460 Test #6639: guest_kernel_stack_protect ................................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 544 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7b0d03cd0 arg=00000000013ff77f self=0000000200000020
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff7b0d04410 arg=00000000013ff650 self=00000002000001e0
GuestKernelStackProtect failed at line 298
FATAL: abort() (SIGABRT) on thread 81912
    #0 0x00007ffd24f81f18 libc.prx+0x41f18
    #1 0x00007ffd251705c1 libc.prx+0x2305c1
    #2 0x000000fc001ff220
  stack return address candidates:
    [rsp+0x8] 0x00007ffd24f82125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd24f82110 libc.prx+0x42110
7454/7460 Test #6655: guest_pthread_start .......................................................................................................***Not Run   0.00 sec
          Start 6691: guest_timed_wait_cpu
7455/7460 Test #6691: guest_timed_wait_cpu ......................................................................................................   Passed    2.99 sec
          Start 6692: guest_short_sleep
7456/7460 Test #6692: guest_short_sleep .........................................................................................................   Passed    2.89 sec
          Start 6693: guest_short_sleep_coarse
7457/7460 Test #6693: guest_short_sleep_coarse ..................................................................................................   Passed    2.86 sec
          Start 6813: guest_named_shm_windows_short_temp_resize_write
7458/7460 Test #6813: guest_named_shm_windows_short_temp_resize_write ...........................................................................   Passed    0.86 sec
          Start 6814: guest_named_shm_windows_long_short_temp_resize_write
7459/7460 Test #6814: guest_named_shm_windows_long_short_temp_resize_write ......................................................................   Passed    1.34 sec
          Start 6935: guest_mutex_contention
7460/7460 Test #6935: guest_mutex_contention ....................................................................................................   Passed    0.73 sec

99% tests passed, 2 tests failed out of 7460

Label Time Summary:
relinker                 =   4.82 sec*proc (9 tests)
tls_function_coverage    =  21.46 sec*proc (34 tests)

Total Test time (real) = 1017.54 sec

The following tests did not run:
	1742 - agc_shader_fusion (Skipped)
	1771 - agc_driver_address_draw_space_reuse (Skipped)
	1772 - agc_driver_address_passes (Skipped)
--
7315/7460 Test #6655: guest_pthread_start .......................................................................................................***Not Run   0.00 sec
          Start  970: public_headers
7316/7460 Test  #970: public_headers ............................................................................................................   Passed   10.91 sec
          Start 3958: agc_shader_disk_cache_large_file
7317/7460 Test #3958: agc_shader_disk_cache_large_file ..........................................................................................   Passed   17.77 sec
          Start 1005: public_headers_compile_34
          Start 1004: public_headers_compile_33
          Start  987: public_headers_compile_16
          Start  973: public_headers_compile_2
7318/7460 Test  #973: public_headers_compile_2 ............................................................................
```
