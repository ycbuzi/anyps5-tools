# #27561 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46261322215
head b872084673 merged into main afc754e4c2 as 6ceae07c79; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 1605s, failed targets 0; run 1: 99% tests passed, 12 tests failed out of 7457; run 2: 99% tests passed, 12 tests failed out of 7457
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_freetype_ot guest_freetype_ot_glyph_mutation_patched guest_freetype_ot_module_service_patched guest_freetype_ot_outline_patched guest_freetype_ot_patched guest_freetype_outline_border_Ot_inside_patched guest_freetype_outline_border_Ot_outside_patched guest_freetype_stream_patched patched_libraries

## failure output
```
6651/7457 Test #6671: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.03 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff759e718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 7336
    #0 0x00007ffd9dfe1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffd9dfe2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffdbe68402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffdbe1dbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffdbe1dcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff759e738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffdc0b32550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff759e7176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff759e71da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff759e713ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff759e71080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ffdbf6b4f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ffdc0b5edcb ntdll.dll+0x7edcb
  all threads:
  thread 4540 '': rip 0x00007ffdc0b83ec4 ntdll.dll+0xa3ec4 rsp 0x000000000109f748 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffdc0aeb77f ntdll.dll+0xb77f
      0x00007ffdbf6b4f80 KERNEL32.DLL+0x14f80
      0x00007ffdc0b5edcb ntdll.dll+0x7edcb
  thread 6648 '': rip 0x00007ffdc0b83ec4 ntdll.dll+0xa3ec4 rsp 0x000000000129f7e8 rbp 0x0000000000000000
--
  14/7457 Test #6671: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.89 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 497 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[src/Thread.cpp:1024 RunThread] RunThread entry=0x7ff759e718e0 arg=0000000000000000 self=0000000200000020
FATAL: abort() (SIGABRT) on thread 121932
    #0 0x00007ffd97ba1f18 libc.prx+0x41f18
  stack return address candidates:
    [rsp+0x8] 0x00007ffd97ba2125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffdbe68402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ffdbe1dbb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ffdbe1dcad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff759e738d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ffdc0b32550 ntdll.dll+0x52550
4501/7457 Test #4518: guest_freetype_ot .........................................................................................................***Failed    0.25 sec
libSceFreeTypeOt: pfr advance null face

          Start 4521: guest_freetype_ot_glyph_mutation_patched
4502/7457 Test #4520: guest_freetype_ot_glyph_mutation ..........................................................................................   Passed    0.13 sec
          Start 4522: guest_freetype_ot_memory
4503/7457 Test #4519: guest_freetype_ot_patched .................................................................................................***Failed    0.24 sec
libSceFreeTypeOt: load requested library

          Start 4523: guest_freetype_ot_raccess
4504/7457 Test #4523: guest_freetype_ot_raccess .................................................................................................   Passed    0.12 sec
          Start 4524: guest_freetype_ot_outline
4505/7457 Test #4521: guest_freetype_ot_glyph_mutation_patched ..................................................................................***Failed    0.24 sec
FreeType Ot glyph mutations: load OT provider

          Start 4525: guest_freetype_ot_outline_patched
4506/7457 Test #4522: guest_freetype_ot_memory ..................................................................................................   Passed    0.24 sec
          Start 4526: guest_freetype_ot_glyph_slot
4507/7457 Test #4524: guest_freetype_ot_outline .................................................................................................   Passed    0.13 sec
          Start 4527: guest_freetype_ot_size_metrics
4508/7457 Test #4526: guest_freetype_ot_glyph_slot ..............................................................................................   Passed    0.13 sec
          Start 4528: guest_freetype_ot_render_internal
4509/7457 Test #4525: guest_freetype_ot_outline_patched .........................................................................................***Failed    0.23 sec
FreeType Ot outline: the module loads

          Start 4529: guest_freetype_ot_system
--
   6/7457 Test #4518: guest_freetype_ot .........................................................................................................***Failed    0.13 sec
libSceFreeTypeOt: pfr advance null face

          Start 6339: video_out_host_fullscreen_window
   7/7457 Test #4519: guest_freetype_ot_patched .................................................................................................***Failed    0.23 sec
libSceFreeTypeOt: load requested library

          Start 6671: guest_cpu_time_clocks
   8/7457 Test #4521: guest_freetype_ot_glyph_mutation_patched ............................................................
```
