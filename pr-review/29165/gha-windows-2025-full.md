# #29165 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47546088820
head 581eaf447a merged into main 048bd28f30 as 8115487aea; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 2959s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7905; run 2: 99% tests passed, 1 tests failed out of 7905
failing on main too: none
new failures: guest_freetype_outline_bitmap

## failure output
```
4819/7905 Test #4835: guest_freetype_outline_bitmap .............................................................................................Exit code 0xc0000409***Exception:   0.19 sec
FreeType outline bitmap check failed at line 140
FATAL: abort() (SIGABRT) on thread 8496
    #0 0x00007ffa693a2be8 libc.prx+0x42be8
    #1 0x00007ffa695a75d9 libc.prx+0x2475d9
    #2 0x00000000009ff180
  stack return address candidates:
    [rsp+0x8] 0x00007ffa693a2e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffa693a2e00 libc.prx+0x42e00
    [rsp+0x38] 0x00007ffa8ec119a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffa8ebf4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff6e30d1829 guest_freetype_outline_bitmap_tests.exe+0x1829
    [rsp+0x118] 0x00007ff6e3178bf3 guest_freetype_outline_bitmap_tests.exe+0xa8bf3
    [rsp+0x148] 0x00007ffa91ae2501 ntdll.dll+0x122501
    [rsp+0x1d0] 0x00007ffa8eb62ac0 ucrtbase.dll+0x12ac0
    [rsp+0x738] 0x00007ffa8eb643a1 ucrtbase.dll+0x143a1
    [rsp+0x838] 0x00007ff6e30d176b guest_freetype_outline_bitmap_tests.exe+0x176b
    [rsp+0x848] 0x00007ff6e316f8c8 guest_freetype_outline_bitmap_tests.exe+0x9f8c8
    [rsp+0x878] 0x00007ff6e30d13ba guest_freetype_outline_bitmap_tests.exe+0x13ba
    [rsp+0x918] 0x00007ff6e30d1080 guest_freetype_outline_bitmap_tests.exe+0x1080
    [rsp+0x958] 0x00007ffa903cdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x988] 0x00007ffa919ff2bc ntdll.dll+0x3f2bc
  all threads:
  thread 7384 '': rip 0x00007ffa91b25f04 ntdll.dll+0x165f04 rsp 0x0000000000e2f738 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa91a44945 ntdll.dll+0x84945
--
   2/7905 Test #4835: guest_freetype_outline_bitmap .............................................................................................Exit code 0xc0000409***Exception:   0.16 sec
FreeType outline bitmap check failed at line 140
FATAL: abort() (SIGABRT) on thread 127976
    #0 0x00007ffa632f2be8 libc.prx+0x42be8
    #1 0x00007ffa634f75d9 libc.prx+0x2475d9
    #2 0x0000000000bff070
  stack return address candidates:
    [rsp+0x8] 0x00007ffa632f2e15 libc.prx+0x42e15
    [rsp+0x28] 0x00007ffa632f2e00 libc.prx+0x42e00
    [rsp+0x38] 0x00007ffa8ec119a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ffa8ebf4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff6e30d1829 guest_freetype_outline_bitmap_tests.exe+0x1829
    [rsp+0x118] 0x00007ff6e3178bf3 guest_freetype_outline_bitmap_tests.exe+0xa8bf3
```
