# #28321 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46755630874
head 633e9ed502 merged into main 7d3d015fee as fdfc9a8a7b; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 820s, failed targets 0; run 1: 99% tests passed, 41 tests failed out of 7498; run 2: 99% tests passed, 42 tests failed out of 7498
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_text
failed in one of the two runs only (not counted): windows_file_writer_failure_text

## failure output
```
1525/7498 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.45 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff6c1b26073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 7332
    #0 0x00007ffaf7631f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffaf7632125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb1bf8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb1c52bb04 ucrtbase.dll+0x7bb04
    [rsp+0x78] 0x00007ffb1e79a8c1 ntdll.dll+0x1a8c1
    [rsp+0x98] 0x00007ff6c1b26073 file_streams_tests.exe+0x26073
    [rsp+0xb8] 0x00007ffb1c52cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe0] 0x00007ff6c1b26073 file_streams_tests.exe+0x26073
    [rsp+0xe8] 0x00007ffaf772a402 libc.prx+0x13a402
    [rsp+0x138] 0x00007ffaf772a3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007ffaf77241ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff6c1b26073 file_streams_tests.exe+0x26073
    [rsp+0x168] 0x00007ff6c1b26073 file_streams_tests.exe+0x26073
    [rsp+0x178] 0x00007ffaf77354c3 libc.prx+0x1454c3
    [rsp+0x190] 0x00007ff6c1b26073 file_streams_tests.exe+0x26073
    [rsp+0x278] 0x00007ffaf7736a4e libc.prx+0x146a4e
--
   9/7498 Test #1517: file_streams ..............................................................................................................Exit code 0xc0000409***Exception:   0.46 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
stderr object works
stdout object works
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff6c1b26073
terminate called after throwing an instance of 'std::runtime_error'
  what():  File stream check failed
FATAL: abort() (SIGABRT) on thread 124240
    #0 0x00007ffaf6d71f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffaf6d72125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb1bf8402b KERNELBASE.dll+0x5402b
1278/7498 Test #1279: guest_allocating_strings ..................................................................................................Exit code 0xc0000409***Exception:   0.17 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=guest_allocating_strings_guest.tmp flags=0x202 nativeFlags=0x8102 mode=0644
[src/Open.cpp:502 sceKernelOpen] open failed path=guest_allocating_strings_guest.tmp resolvedPath=D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libc\guest_allocating_strings_guest.tmp result=0x80020016
FATAL: abort() (SIGABRT) on thread 716
    #0 0x00007ffaf7631f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffaf7632125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffb1bf8402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffb1c52bb04 ucrtbase.dll+0x7bb04
    [rsp+0x48] 0x00007ffb1c4c208b ucrtbase.dll+0x1208b
    [rsp+0x78] 0x00007ffaf8572525 libkernel.prx+0x52525
    [rsp+0xb8] 0x00007ffb1c52cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff7a94c9607 guest_allocating_strings_tests.exe+0x9607
    [rsp+0x138] 0x00007ffb1e7b49fe ntdll.dll+0x349fe
    [rsp+0x178] 0x00007ffb1e79b57d ntdll.dll+0x1b57d
    [rsp+0x368] 0x00007ff7a94c176b guest_allocating_strings_tests.exe+0x176b
    [rsp+0x378] 0x00007ff7a94c1d68 guest_allocating_strings_tests.exe+0x1d68
    [rsp+0x3a8] 0x00007ff7a94c13ba guest_allocating_strings_tests.exe+0x13ba
    [rsp+0x448] 0x00007ff7a94c1080 guest_allocating_strings_tests.exe+0x1080
    [rsp+0x488] 0x00007ffb1cd54f80 KERNEL32.DLL+0x14f80
    [rsp+0x4b8] 0x00007ffb1e7fedcb ntdll.dll+0x7edcb
  all threads:
  thread 6608 '': rip 0x00007ffb1e823ec4 ntdll.dll+0xa3ec4 rsp 0x00000000013ef6b8 rbp 0x0000000000000000
    stack return address candidates:
--
   4/7498 Test #1279: guest_allocating_strings ..................................................................................................Exit code 0xc0000409***Exception:   0.18 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 498 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Open.cpp:484 sceKernelOpen] path=guest_allocating_strings_guest.tmp flags=0x202 nativeFlags=0x8102 mode=0644
[src/Open.cpp:502 sceKernelOpen] open failed path=guest_allocating_strings_guest.tmp resolvedPath=D:\a\AnyPS5\AnyPS5\build\core\libs\prx\libc\guest_allocating_strin
```
