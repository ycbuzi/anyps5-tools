# #28255 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46271466463
head e15a5cdfe0 merged into main 6b222c7ccd as 2162d524d6; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 1 in 665s, failed targets 1; run 1: 99% tests passed, 4 tests failed out of 7460; run 2: 99% tests passed, 4 tests failed out of 7460
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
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
[8622/12884] Building CXX object core/libs/prx/libkernel/CMakeFiles/guest_socket_options_tests.dir/__/__/tests/GuestSocketOptions.cpp.obj
[8623/12884] Building CXX object core/libs/prx/libkernel/CMakeFiles/guest_socket_stream_options_tests.dir/__/__/tests/GuestSocketStreamOptions.cpp.obj
```

## failure output
```
6619/7460 Test #6639: guest_kernel_stack_protect ................................................................................................Exit code 0xc0000409***Exception:   0.32 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6ebfb3cd0 arg=000000000143fa9f self=0000000200000020
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6ebfb4410 arg=000000000143f970 self=00000002000001e0
GuestKernelStackProtect failed at line 298
FATAL: abort() (SIGABRT) on thread 4788
    #0 0x00007ffc2c691f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc2c692125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc46ac402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc469dbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc469dcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff6ebfb1dcc guest_kernel_stack_protect_tests.exe+0x1dcc
    [rsp+0x168] 0x00007ff6ebfb1d30 guest_kernel_stack_protect_tests.exe+0x1d30
    [rsp+0x178] 0x00007ffc2d316699 libkernel.prx+0x96699
    [rsp+0x1b8] 0x00007ff6ebfb44ba guest_kernel_stack_protect_tests.exe+0x44ba
    [rsp+0x2a8] 0x00007ffc2d30dd44 libkernel.prx+0x8dd44
    [rsp+0x3e8] 0x00007ffc2d315b09 libkernel.prx+0x95b09
    [rsp+0x418] 0x00007ff6ebfb4410 guest_kernel_stack_protect_tests.exe+0x4410
    [rsp+0x460] 0x00007ff6ebfb4410 guest_kernel_stack_protect_tests.exe+0x4410
    [rsp+0x4b0] 0x00007ffc2d3c67d0 libkernel.prx+0x1467d0
    [rsp+0x4d0] 0x00007ffc2d3c6c20 libkernel.prx+0x146c20
    [rsp+0x4d8] 0x00007ffc2d3c6c60 libkernel.prx+0x146c60
    [rsp+0x5e8] 0x00007ffc46986b4c ucrtbase.dll+0x26b4c
    [rsp+0x618] 0x00007ffc47bb4f80 KERNEL32.DLL+0x14f80
--
   3/7460 Test #6639: guest_kernel_stack_protect ................................................................................................Exit code 0xc0000409***Exception:   0.15 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V45 96-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6ebfb3cd0 arg=00000000005ffc0f self=0000000200000020
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff6ebfb4410 arg=00000000005ffae0 self=00000002000001e0
GuestKernelStackProtect failed at line 298
FATAL: abort() (SIGABRT) on thread 103840
    #0 0x00007ffc256e1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffc256e2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc46ac402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffc469dbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffc469dcad1 ucrtbase.dll+0x7cad1
7456/7460 Test #6655: guest_pthread_start .......................................................................................................***Not Run   0.00 sec
          Start 6691: guest_timed_wait_cpu
7457/7460 Test #6691: guest_timed_wait_cpu ......................................................................................................   Passed    2.84 sec
          Start 6692: guest_short_sleep
7458/7460 Test #6692: guest_short_sleep .........................................................................................................   Passed    2.88 sec
          Start 6693: guest_short_sleep_coarse
7459/7460 Test #6693: guest_short_sleep_coarse ..................................................................................................   Passed    2.86 sec
          Start 6935: guest_mutex_contention
7460/7460 Test #6935: guest_mutex_contention ....................................................................................................   Passed    0.57 sec

99% tests passed, 4 tests failed out of 7460

Label Time Summary:
relinker                 =   3.88 sec*proc (9 tests)
tls_function_coverage    =  11.56 sec*proc (34 tests)

Total Test time (real) = 680.06 sec

The following tests did not run:
	1742 - agc_shader_fusion (Skipped)
	1771 - agc_driver_address_draw_space_reuse (Skipped)
	1772 - agc_driver_address_passes (Skipped)
	1773 - agc_driver_alias_copy_label (Skipped)
	1774 - agc_driver_alpha_to_coverage (Skipped)
	1775 - agc_driver_array_layer_target (Skipped)
	1776 - agc_driver_async_draw_compile (Skipped)
--
7317/7460 Test #6655: guest_pthread_start .......................................................................................................***Not Run   0.00 sec
          Start  970: public_headers
7318/7460 Test  #970: public_headers ............................................................................................................   Passed    5.64 sec
          Start 3958: agc_shader_disk_cache_large_file
7319/7460 Test #3958: agc_shader_disk_cache_large_file ..........................................................................................   Passed   16.83 sec
          Start 1005: public_headers_compile_34
          Start 1004: public_headers_compile_33
          Start  987: public_headers_compile_16
          Start  973: public_headers_compile_2
7320/7460 Test  #973: public_headers_compile_2 ..................................................................................................   Passed    4.89 sec
          Start  999: public_headers_compile_28
7321/7460 Test  #987: public_headers_compile_16 ........................................................
```
