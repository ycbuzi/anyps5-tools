# #23004 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47288746963
head 7384a5b5aa merged into main 6d99b6a9f2 as 1981b2cd2e; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 3223s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7634; run 2: 99% tests passed, 1 tests failed out of 7634
failing on main too: none
new failures: agc_driver_satomic_translation

## failure output
```
3678/7634 Test #3676: agc_driver_satomic_translation ............................................................................................Exit code 0xc0000409***Exception:   0.13 sec
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff71d0401ff
terminate called after throwing an instance of 'std::runtime_error'
  what():  s_atomic: s_atomic_umax did not write the returned value
FATAL: abort() (SIGABRT) on thread 3056
    #0 0x00007ffb3bf52ba8 libc.prx+0x42ba8
    #1 0x00007ffb3c1495d9 libc.prx+0x2395d9
    #2 0x00000000005ff0d0
  stack return address candidates:
    [rsp+0x8] 0x00007ffb3bf52dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffb3bf52dc0 libc.prx+0x42dc0
    [rsp+0x38] 0x00007ffb753619a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ff71d0401ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0xb8] 0x00007ffb75344ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe0] 0x00007ff71d0401ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0xe8] 0x00007ffb3c04e442 libc.prx+0x13e442
    [rsp+0x138] 0x00007ffb3c04e400 libc.prx+0x13e400
    [rsp+0x148] 0x00007ffb3c0481ec libc.prx+0x1381ec
    [rsp+0x150] 0x00007ff71d0401ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x168] 0x00007ff71d0401ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x178] 0x00007ffb3c059503 libc.prx+0x149503
    [rsp+0x190] 0x00007ff71d0401ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x278] 0x00007ffb3c05aa8e libc.prx+0x14aa8e
    [rsp+0x2a8] 0x00007ff71d0401ff agc_driver_satomic_translation_tests.exe+0x901ff
    [rsp+0x338] 0x00007ff71cfb2477 agc_driver_satomic_translation_tests.exe+0x2477
    [rsp+0xc08] 0x00007ff71d04090b agc_driver_satomic_translation_tests.exe+0x9090b
--
   2/7634 Test #3676: agc_driver_satomic_translation ............................................................................................Exit code 0xc0000409***Exception:   0.13 sec
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff71d0401ff
terminate called after throwing an instance of 'std::runtime_error'
  what():  s_atomic: s_atomic_umax did not write the returned value
FATAL: abort() (SIGABRT) on thread 127012
    #0 0x00007ffb3bf52ba8 libc.prx+0x42ba8
    #1 0x00007ffb3c1495d9 libc.prx+0x2395d9
    #2 0x00000000007fea10
  stack return address candidates:
    [rsp+0x8] 0x00007ffb3bf52dd5 libc.prx+0x42dd5
    [rsp+0x28] 0x00007ffb3bf52dc0 libc.prx+0x42dc0
    [rsp+0x38] 0x00007ffb753619a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ff71d0401ff agc_driver_satomic_translation_tests.exe+0x901ff
```
