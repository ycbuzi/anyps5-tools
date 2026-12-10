# #29268 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48440307028
head 5e9e25e857 merged into main d17a5e5c03 as 771a94689c; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 2984s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 8395; run 2: 99% tests passed, 2 tests failed out of 8395
failing on main too: none
new failures: guest_libcxx_istringstream_vtable guest_libcxx_ostringstream_vtable

## failure output
```
2012/8395 Test #2008: guest_libcxx_istringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.36 sec
check failed at line 170
FATAL: abort() (SIGABRT) on thread 1608
    #0 0x00007ffa4d1f7be8 libc.prx+0x47be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffa4d1f7e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffa7329b82e ucrtbase.dll+0x7b82e
    [rsp+0x28] 0x00007ffa4d27714c libc.prx+0xc714c
    [rsp+0x48] 0x00007ffa7329bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff6e9151ed0 guest_libcxx_istringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007ffa7329cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff6e915181b guest_libcxx_istringstream_vtable_tests.exe+0x181b
    [rsp+0x138] 0x00007ff6e9151b49 guest_libcxx_istringstream_vtable_tests.exe+0x1b49
    [rsp+0x338] 0x00007ff6e91598a1 guest_libcxx_istringstream_vtable_tests.exe+0x98a1
    [rsp+0x418] 0x00007ff6e915176b guest_libcxx_istringstream_vtable_tests.exe+0x176b
    [rsp+0x428] 0x00007ff6e9152088 guest_libcxx_istringstream_vtable_tests.exe+0x2088
    [rsp+0x458] 0x00007ff6e91513ba guest_libcxx_istringstream_vtable_tests.exe+0x13ba
    [rsp+0x4f8] 0x00007ff6e9151080 guest_libcxx_istringstream_vtable_tests.exe+0x1080
    [rsp+0x538] 0x00007ffa746e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x568] 0x00007ffa75c3edcb ntdll.dll+0x7edcb
  all threads:
  thread 6440 '': rip 0x00007ffa75c63244 ntdll.dll+0xa3244 rsp 0x0000000000ecf6c8 rbp 0x0000000000000001
    stack return address candidates:
      0x00007ffa75bd0085 ntdll.dll+0x10085
      0x00007ffa75bc94c2 ntdll.dll+0x94c2
      0x00007ffa75bc773a ntdll.dll+0x773a
--
   2/8395 Test #2008: guest_libcxx_istringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.37 sec
check failed at line 170
FATAL: abort() (SIGABRT) on thread 9060
    #0 0x00007ffa4d1f7be8 libc.prx+0x47be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffa4d1f7e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffa7329b82e ucrtbase.dll+0x7b82e
    [rsp+0x28] 0x00007ffa4d27714c libc.prx+0xc714c
    [rsp+0x48] 0x00007ffa7329bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff6e9151ed0 guest_libcxx_istringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007ffa7329cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff6e915181b guest_libcxx_istringstream_vtable_tests.exe+0x181b
    [rsp+0x138] 0x00007ff6e9151b49 guest_libcxx_istringstream_vtable_tests.exe+0x1b49
2016/8395 Test #2012: guest_libcxx_ostringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.34 sec
check failed at line 169
FATAL: abort() (SIGABRT) on thread 6816
    #0 0x00007ffa4d1f7be8 libc.prx+0x47be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffa4d1f7e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffa7329b82e ucrtbase.dll+0x7b82e
    [rsp+0x28] 0x00007ffa4d27714c libc.prx+0xc714c
    [rsp+0x48] 0x00007ffa7329bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff7c5b91ed0 guest_libcxx_ostringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007ffa7329cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff7c5b9181b guest_libcxx_ostringstream_vtable_tests.exe+0x181b
    [rsp+0x138] 0x00007ff7c5b91b49 guest_libcxx_ostringstream_vtable_tests.exe+0x1b49
    [rsp+0x338] 0x00007ff7c5b998a1 guest_libcxx_ostringstream_vtable_tests.exe+0x98a1
    [rsp+0x418] 0x00007ff7c5b9176b guest_libcxx_ostringstream_vtable_tests.exe+0x176b
    [rsp+0x428] 0x00007ff7c5b92088 guest_libcxx_ostringstream_vtable_tests.exe+0x2088
    [rsp+0x458] 0x00007ff7c5b913ba guest_libcxx_ostringstream_vtable_tests.exe+0x13ba
    [rsp+0x4f8] 0x00007ff7c5b91080 guest_libcxx_ostringstream_vtable_tests.exe+0x1080
    [rsp+0x538] 0x00007ffa746e4f80 KERNEL32.DLL+0x14f80
    [rsp+0x568] 0x00007ffa75c3edcb ntdll.dll+0x7edcb
  all threads:
  thread 3564 '': rip 0x00007ffa75c63ec4 ntdll.dll+0xa3ec4 rsp 0x000000000121f908 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ffa75bcb77f ntdll.dll+0xb77f
      0x00007ffa746e4f80 KERNEL32.DLL+0x14f80
      0x00007ffa75c3edcb ntdll.dll+0x7edcb
--
   3/8395 Test #2012: guest_libcxx_ostringstream_vtable .........................................................................................Exit code 0xc0000409***Exception:   0.41 sec
check failed at line 169
FATAL: abort() (SIGABRT) on thread 9468
    #0 0x00007ffa4d1f7be8 libc.prx+0x47be8
  stack return address candidates:
    [rsp+0x8] 0x00007ffa4d1f7e72 libc.prx+0x47e72
    [rsp+0x18] 0x00007ffa7329b82e ucrtbase.dll+0x7b82e
    [rsp+0x28] 0x00007ffa4d27714c libc.prx+0xc714c
    [rsp+0x48] 0x00007ffa7329bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff7c5b91ed0 guest_libcxx_ostringstream_vtable_tests.exe+0x1ed0
    [rsp+0xc8] 0x00007ffa7329cad1 ucrtbase.dll+0x7cad1
    [rsp+0xf8] 0x00007ff7c5b9181b guest_libcxx_ostringstream_vtable_tests.exe+0x181b
    [rsp+0x138] 0x00007ff7c5b91b49 guest_libcxx_ostringstream_vtable_tests.exe+0x1b49
```
