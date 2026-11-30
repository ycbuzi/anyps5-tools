# #26405 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46317293605
head a9f87aed6b merged into main 1f27e2abfa as 458c600ba7; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 680s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7462; run 2: 99% tests passed, 1 tests failed out of 7462
failing on main too: none
new failures: guest_jxr_wmp

## failure output
```
5046/7462 Test #5058: guest_jxr_wmp .............................................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[libc] unhandled exception 'St16invalid_argument' thrown from 00007ffc96dc6109
terminate called after throwing an instance of 'std::invalid_argument'
  what():  JXR WMP stream has no Write callback
FATAL: abort() (SIGABRT) on thread 1040
    #0 0x00007ffc97931f18 libc.prx+0x41f18
    #1 0x00007ffc97b205c1 libc.prx+0x2305c1
    #2 0x0000000000bff0c0
  stack return address candidates:
    [rsp+0x8] 0x00007ffc97932125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc97932110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffcb18c19a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ffc96dc6109 libSceJxr.prx+0x76109
    [rsp+0xb8] 0x00007ffcb18a4ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe0] 0x00007ffc96dc6109 libSceJxr.prx+0x76109
    [rsp+0xe8] 0x00007ffc97a2a042 libc.prx+0x13a042
    [rsp+0x138] 0x00007ffc97a2a000 libc.prx+0x13a000
    [rsp+0x148] 0x00007ffc97a23dec libc.prx+0x133dec
    [rsp+0x150] 0x00007ffc96dc6109 libSceJxr.prx+0x76109
    [rsp+0x168] 0x00007ffc96dc6109 libSceJxr.prx+0x76109
    [rsp+0x178] 0x00007ffc97a35103 libc.prx+0x145103
    [rsp+0x190] 0x00007ffc96dc6109 libSceJxr.prx+0x76109
    [rsp+0x1a0] 0x00007ffc96d59760 libSceJxr.prx+0x9760
    [rsp+0x278] 0x00007ffc97a3668e libc.prx+0x14668e
    [rsp+0x2a8] 0x00007ffc96dc6109 libSceJxr.prx+0x76109
    [rsp+0x2c0] 0x00007ffcb1812ac0 ucrtbase.dll+0x12ac0
--
   2/7462 Test #5058: guest_jxr_wmp .............................................................................................................Exit code 0xc0000409***Exception:   0.21 sec
[libc] unhandled exception 'St16invalid_argument' thrown from 00007ffc95246109
terminate called after throwing an instance of 'std::invalid_argument'
  what():  JXR WMP stream has no Write callback
FATAL: abort() (SIGABRT) on thread 131012
    #0 0x00007ffc85a41f18 libc.prx+0x41f18
    #1 0x00007ffc85c305c1 libc.prx+0x2305c1
    #2 0x0000000000ffeda0
  stack return address candidates:
    [rsp+0x8] 0x00007ffc85a42125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffc85a42110 libc.prx+0x42110
    [rsp+0x38] 0x00007ffcb18c19a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ffc95246109 libSceJxr.prx+0x76109
```
