# #29268 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48440307028
head 5e9e25e857 merged into main d17a5e5c03 as a7839cec3b; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3908s, failed targets 0; run 1: 99% tests passed, 3 tests failed out of 8395; run 2: 99% tests passed, 3 tests failed out of 8395
failing on main too: windows_monitorx_emulation
new failures: guest_libcxx_istringstream_vtable guest_libcxx_ostringstream_vtable

## failure output
```
2018/8395 Test #2008: guest_libcxx_istringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.17 sec
check failed at line 170
FATAL: abort() (SIGABRT) on thread 8336
    #0 0x00007fff9c047be8 libc.prx+0x47be8
    #1 0x00007fff9c271779 libc.prx+0x271779
    #2 0x00000000009ff840
  stack return address candidates:
    [rsp+0x8] 0x00007fff9c047e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007fffc2b332d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007fffc2b719a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ff6e1731ed0 guest_libcxx_istringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007fffc2b54ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff6e173181b guest_libcxx_istringstream_vtable_tests.exe+0x181b
    [rsp+0x138] 0x00007ff6e1731b49 guest_libcxx_istringstream_vtable_tests.exe+0x1b49
    [rsp+0x338] 0x00007ff6e17398a1 guest_libcxx_istringstream_vtable_tests.exe+0x98a1
    [rsp+0x348] 0x00007fffc2ac489e ucrtbase.dll+0x1489e
    [rsp+0x418] 0x00007ff6e173176b guest_libcxx_istringstream_vtable_tests.exe+0x176b
    [rsp+0x428] 0x00007ff6e1732088 guest_libcxx_istringstream_vtable_tests.exe+0x2088
    [rsp+0x458] 0x00007ff6e17313ba guest_libcxx_istringstream_vtable_tests.exe+0x13ba
    [rsp+0x4f8] 0x00007ff6e1731080 guest_libcxx_istringstream_vtable_tests.exe+0x1080
    [rsp+0x538] 0x00007fffc56cdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x568] 0x00007fffc595f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 6352 '': rip 0x00007fffc5a85f04 ntdll.dll+0x165f04 rsp 0x0000000000eafb88 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffc59a4945 ntdll.dll+0x84945
--
   1/8395 Test #2008: guest_libcxx_istringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.17 sec
check failed at line 170
FATAL: abort() (SIGABRT) on thread 10144
    #0 0x00007fff9c047be8 libc.prx+0x47be8
    #1 0x00007fff9c271779 libc.prx+0x271779
    #2 0x0000000000dff7e0
  stack return address candidates:
    [rsp+0x8] 0x00007fff9c047e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007fffc2b332d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007fffc2b719a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ff6e1731ed0 guest_libcxx_istringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007fffc2b54ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff6e173181b guest_libcxx_istringstream_vtable_tests.exe+0x181b
2020/8395 Test #2012: guest_libcxx_ostringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.14 sec
check failed at line 169
FATAL: abort() (SIGABRT) on thread 8604
    #0 0x00007fff9c047be8 libc.prx+0x47be8
    #1 0x00007fff9c271779 libc.prx+0x271779
    #2 0x00000000005ff4b0
  stack return address candidates:
    [rsp+0x8] 0x00007fff9c047e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007fffc2b332d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007fffc2b719a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ff68bf91ed0 guest_libcxx_ostringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007fffc2b54ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff68bf9181b guest_libcxx_ostringstream_vtable_tests.exe+0x181b
    [rsp+0x138] 0x00007ff68bf91b49 guest_libcxx_ostringstream_vtable_tests.exe+0x1b49
    [rsp+0x338] 0x00007ff68bf998a1 guest_libcxx_ostringstream_vtable_tests.exe+0x98a1
    [rsp+0x348] 0x00007fffc2ac489e ucrtbase.dll+0x1489e
    [rsp+0x418] 0x00007ff68bf9176b guest_libcxx_ostringstream_vtable_tests.exe+0x176b
    [rsp+0x428] 0x00007ff68bf92088 guest_libcxx_ostringstream_vtable_tests.exe+0x2088
    [rsp+0x458] 0x00007ff68bf913ba guest_libcxx_ostringstream_vtable_tests.exe+0x13ba
    [rsp+0x4f8] 0x00007ff68bf91080 guest_libcxx_ostringstream_vtable_tests.exe+0x1080
    [rsp+0x538] 0x00007fffc56cdd37 KERNEL32.DLL+0x2dd37
    [rsp+0x568] 0x00007fffc595f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 8296 '': rip 0x00007fffc5a85f04 ntdll.dll+0x165f04 rsp 0x0000000000a2fab8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fffc59a4945 ntdll.dll+0x84945
--
   3/8395 Test #2012: guest_libcxx_ostringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.22 sec
check failed at line 169
FATAL: abort() (SIGABRT) on thread 5792
    #0 0x00007fff9c047be8 libc.prx+0x47be8
    #1 0x00007fff9c271779 libc.prx+0x271779
    #2 0x0000000000bff670
  stack return address candidates:
    [rsp+0x8] 0x00007fff9c047e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007fffc2b332d6 ucrtbase.dll+0x832d6
    [rsp+0x48] 0x00007fffc2b719a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007ff68bf91ed0 guest_libcxx_ostringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007fffc2b54ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xf8] 0x00007ff68bf9181b guest_libcxx_ostringstream_vtable_tests.exe+0x181b
2053/8395 Test #2053: windows_monitorx_emulation ................................................................................................***Exception: SegFault  0.12 sec

FATAL: unhandled exception 0xc0000005 on thread 6492 ''
  rip 0x000000fc00200fed
  read of 0xffffffffffffffff
  rax 0000000000000000 rbx 0000000040000000 rcx 000000fc00200fed rdx 0123456789abcdef
  rsi 00000000007ffd10 rdi 00000000007ffd40 rbp 00007fffc56c3dd0 rsp 00000000007ffbd8
  r8  1111222233334444 r9  5555666677778888 r10 9999aaaabbbbcccc r11 ddddeeeeffff0000
  r12 00007fffc56db7d0 r13 0000000000000000 r14 000000fc00200000 r15 0000000000001000
  [rsi] 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000
  [rdi] 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000 0000000000000000
  [r12] cc0004ecf125ff48 cccccccccccccccc cccccccccccccccc cccccccccccccccc cc0004e5c125ff48 cccccccccccccccc 245c8948cccccccc 575618246c894808
  [r14] 0000
```
