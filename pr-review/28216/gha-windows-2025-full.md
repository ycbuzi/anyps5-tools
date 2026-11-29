# #28216 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46239924030
head a104ba5cf1 merged into main 1f56d72520 as ca2f1a1de6; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 1439s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7443; run 2: 99% tests passed, 1 tests failed out of 7443
failing on main too: none
new failures: scalar_scratch_load

## failure output
```
4072/7443 Test #4087: scalar_scratch_load .......................................................................................................Exit code 0xc0000409***Exception:   0.14 sec
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff63111c878
terminate called after throwing an instance of 'std::runtime_error'
  what():  scalar scratch load regression
FATAL: abort() (SIGABRT) on thread 2880
    #0 0x00007ffd3b161f18 libc.prx+0x41f18
    #1 0x00007ffd3b3505c1 libc.prx+0x2305c1
    #2 0x0000000000c1eeb0
  stack return address candidates:
    [rsp+0x8] 0x00007ffd3b162125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd3b162110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffd58a019a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ff63111c878 scalar_scratch_load_tests.exe+0x8c878
    [rsp+0xb8] 0x00007ffd589e4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe0] 0x00007ff63111c878 scalar_scratch_load_tests.exe+0x8c878
    [rsp+0xe8] 0x00007ffd3b259e42 libc.prx+0x139e42
    [rsp+0x138] 0x00007ffd3b259e00 libc.prx+0x139e00
    [rsp+0x148] 0x00007ffd3b253bec libc.prx+0x133bec
    [rsp+0x150] 0x00007ff63111c878 scalar_scratch_load_tests.exe+0x8c878
    [rsp+0x168] 0x00007ff63111c878 scalar_scratch_load_tests.exe+0x8c878
    [rsp+0x178] 0x00007ffd3b264f03 libc.prx+0x144f03
    [rsp+0x190] 0x00007ff63111c878 scalar_scratch_load_tests.exe+0x8c878
    [rsp+0x278] 0x00007ffd3b26648e libc.prx+0x14648e
    [rsp+0x2a8] 0x00007ff63111c878 scalar_scratch_load_tests.exe+0x8c878
    [rsp+0x2e8] 0x00007ff631091cf3 scalar_scratch_load_tests.exe+0x1cf3
    [rsp+0xb18] 0x00007ff63111cd2e scalar_scratch_load_tests.exe+0x8cd2e
--
   2/7443 Test #4087: scalar_scratch_load .......................................................................................................Exit code 0xc0000409***Exception:   0.19 sec
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff63111c878
terminate called after throwing an instance of 'std::runtime_error'
  what():  scalar scratch load regression
FATAL: abort() (SIGABRT) on thread 121728
    #0 0x00007ffd31981f18 libc.prx+0x41f18
    #1 0x00007ffd31b705c1 libc.prx+0x2305c1
    #2 0x0000000000bfef10
  stack return address candidates:
    [rsp+0x8] 0x00007ffd31982125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffd31982110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffd58a019a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ff63111c878 scalar_scratch_load_tests.exe+0x8c878
```
