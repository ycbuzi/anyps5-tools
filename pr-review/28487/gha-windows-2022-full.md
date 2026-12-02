# #28487 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46755630874
head 89e1cb2751 merged into main 7d3d015fee as b61e490e76; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1287s, failed targets 0; run 1: 99% tests passed, 42 tests failed out of 7513; run 2: 99% tests passed, 43 tests failed out of 7513
failing on main too: guest_kernel_sys_ksem video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text
failed in one of the two runs only (not counted): guest_semaphore_handoff windows_file_writer_failure_text

## failure output
```
1525/7513 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff7be136073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 3284
    #0 0x00007ffebd6b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffebd6b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee120402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffee16ebb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffee3c1a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff7be136073 file_streams_tests.exe+0x26073
    [rsp+0xb8] 0x00007ffee16ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff7be136073 file_streams_tests.exe+0x26073
    [rsp+0xe8] 0x00007ffebd7aa402 libc.prx+0x13a402
    [rsp+0x138] 0x00007ffebd7aa3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007ffebd7a41ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff7be136073 file_streams_tests.exe+0x26073
    [rsp+0x168] 0x00007ff7be136073 file_streams_tests.exe+0x26073
    [rsp+0x178] 0x00007ffebd7b54c3 libc.prx+0x1454c3
    [rsp+0x190] 0x00007ff7be136073 file_streams_tests.exe+0x26073
    [rsp+0x278] 0x00007ffebd7b6a4e libc.prx+0x146a4e
--
   7/7513 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.39 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff7be136073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 122024
    #0 0x00007ffebd171f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffebd172125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee120402b KERNELBASE.dll+0x5402b
1280/7513 Test #1279: guest_allocating_strings ..................................................................................................Exit code 0xc0000409***Exception:   0.26 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 499 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=guest_allocating_strings_guest.tmp flags=0x202 nativeFlags=0x8102 mode=0644
[src/Open.cpp:502 sceKernelOpen] open failed path=guest_allocating_strings_guest.tmp resolvedPath=D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libc\guest_allocating_strings_guest.tmp result=0x80020016
FATAL: abort() (SIGABRT) on thread 6768
    #0 0x00007ffebd6b1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffebd6b2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee120402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffee16ebb04 ucrtbase.dll+0x7bb04
    [rsp+0x48] 0x00007ffee168208b ucrtbase.dll+0x1208b
    [rsp+0x78] 0x00007ffebd272525 libkernel.prx+0x52525
    [rsp+0xb8] 0x00007ffee16ecad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7af199607 guest_allocating_strings_tests.exe+0x9607
    [rsp+0x138] 0x00007ffee3c349fe ntdll.dll+0x349fe
    [rsp+0x178] 0x00007ffee3c1b57d ntdll.dll+0x1b57d
    [rsp+0x368] 0x00007ff7af19176b guest_allocating_strings_tests.exe+0x176b
    [rsp+0x378] 0x00007ff7af191d68 guest_allocating_strings_tests.exe+0x1d68
    [rsp+0x3a8] 0x00007ff7af1913ba guest_allocating_strings_tests.exe+0x13ba
    [rsp+0x448] 0x00007ff7af191080 guest_allocating_strings_tests.exe+0x1080
    [rsp+0x488] 0x00007ffee27e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x4b8] 0x00007ffee3c7edcb ntdll.dll+0x7edcb
  all threads:
  thread 4524 '': rip 0x00007ffee3ca3ec4 ntdll.dll+0xa3ec4 rsp 0x0000000000e8fad8 rbp 0x0000000000000000
    stack return address candidates:
--
   4/7513 Test #1279: guest_allocating_strings ..................................................................................................Exit code 0xc0000409***Exception:   0.23 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=guest_allocating_strings_guest.tmp flags=0x202 nativeFlags=0x8102 mode=0644
[src/Open.cpp:502 sceKernelOpen] open failed path=guest_allocating_strings_guest.tmp resolvedPath=D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libc\guest_allocating_stri
```
