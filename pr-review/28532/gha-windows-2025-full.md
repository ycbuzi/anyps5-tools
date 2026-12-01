# #28532 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46680371785
head 6e98ef37a8 merged into main 4a7fd1c405 as 716f8931f5; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 760s, failed targets 0; run 1: 99% tests passed, 8 tests failed out of 7497; run 2: 99% tests passed, 8 tests failed out of 7497
failing on main too: none
new failures: guest_libressl3_ecdsa_sig guest_libressl3_rsa_getters guest_libressl_bio_patched guest_libressl_cmac_patched guest_libressl_protocol_nid net_ipv6only_patched net_reuseport_patched patched_libraries

## failure output
```
5326/7497 Test #5345: guest_libressl3_ecdsa_sig .................................................................................................Exit code 0xc0000409***Exception:   0.13 sec
LibreSSL3 ECDSA signature getter check failed at line 65
FATAL: abort() (SIGABRT) on thread 9224
    #0 0x00007ffee0771f18 libc.prx+0x41f18
    #1 0x00007ffee09605c1 libc.prx+0x2305c1
    #2 0x000000000083f4f0
  stack return address candidates:
    [rsp+0x8] 0x00007ffee0772125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee0772110 libc.prx+0x42110
    [rsp+0x38] 0x00007fff178319a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007fff17814ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff712d5181b guest_libressl3_ecdsa_sig_tests.exe+0x181b
    [rsp+0x128] 0x00007ff712d59d09 guest_libressl3_ecdsa_sig_tests.exe+0x9d09
    [rsp+0x1c8] 0x00007fff177843a1 ucrtbase.dll+0x143a1
    [rsp+0x2c8] 0x00007ff712d5176b guest_libressl3_ecdsa_sig_tests.exe+0x176b
    [rsp+0x2d8] 0x00007ff712d51a18 guest_libressl3_ecdsa_sig_tests.exe+0x1a18
    [rsp+0x308] 0x00007ff712d513ba guest_libressl3_ecdsa_sig_tests.exe+0x13ba
    [rsp+0x3a8] 0x00007ff712d51080 guest_libressl3_ecdsa_sig_tests.exe+0x1080
    [rsp+0x3e8] 0x00007fff1923dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x418] 0x00007fff19c5f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 7032 '': rip 0x00007fff19d85f04 ntdll.dll+0x165f04 rsp 0x0000000000d5f4f8 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff19ca4945 ntdll.dll+0x84945
      0x00007fff1923dd37 KERNEL32.DLL+0x2dd37
      0x00007fff19c5f2bc ntdll.dll+0x3f2bc
--
   5/7497 Test #5345: guest_libressl3_ecdsa_sig .................................................................................................Exit code 0xc0000409***Exception:   0.17 sec
LibreSSL3 ECDSA signature getter check failed at line 65
FATAL: abort() (SIGABRT) on thread 124484
    #0 0x00007ffee9261f18 libc.prx+0x41f18
    #1 0x00007ffee94505c1 libc.prx+0x2305c1
    #2 0x00000000011ffaf0
  stack return address candidates:
    [rsp+0x8] 0x00007ffee9262125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee9262110 libc.prx+0x42110
    [rsp+0x38] 0x00007fff178319a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007fff17814ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff712d5181b guest_libressl3_ecdsa_sig_tests.exe+0x181b
    [rsp+0x128] 0x00007ff712d59d09 guest_libressl3_ecdsa_sig_tests.exe+0x9d09
5335/7497 Test #5351: guest_libressl3_rsa_getters ...............................................................................................Exit code 0xc0000409***Exception:   0.11 sec
LibreSSL3 RSA getter check failed at line 196
FATAL: abort() (SIGABRT) on thread 6344
    #0 0x00007ffee0771f18 libc.prx+0x41f18
    #1 0x00007ffee09605c1 libc.prx+0x2305c1
    #2 0x00000000009ff440
  stack return address candidates:
    [rsp+0x8] 0x00007ffee0772125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee0772110 libc.prx+0x42110
    [rsp+0x38] 0x00007fff178319a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007fff17814ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff6abbd181b guest_libressl3_rsa_getters_tests.exe+0x181b
    [rsp+0x128] 0x00007ff6abbdaa5a guest_libressl3_rsa_getters_tests.exe+0xaa5a
    [rsp+0x178] 0x00007fff1778489e ucrtbase.dll+0x1489e
    [rsp+0x248] 0x00007ff6abbd176b guest_libressl3_rsa_getters_tests.exe+0x176b
    [rsp+0x258] 0x00007ff6abbd2108 guest_libressl3_rsa_getters_tests.exe+0x2108
    [rsp+0x288] 0x00007ff6abbd13ba guest_libressl3_rsa_getters_tests.exe+0x13ba
    [rsp+0x328] 0x00007ff6abbd1080 guest_libressl3_rsa_getters_tests.exe+0x1080
    [rsp+0x368] 0x00007fff1923dd37 KERNEL32.DLL+0x2dd37
    [rsp+0x398] 0x00007fff19c5f2bc ntdll.dll+0x3f2bc
  all threads:
  thread 5920 '': rip 0x00007fff19d85f04 ntdll.dll+0x165f04 rsp 0x0000000000d7fc28 rbp 0x0000000000000000
    stack return address candidates:
      0x00007fff19ca4945 ntdll.dll+0x84945
      0x00007fff1923dd37 KERNEL32.DLL+0x2dd37
      0x00007fff19c5f2bc ntdll.dll+0x3f2bc
--
   6/7497 Test #5351: guest_libressl3_rsa_getters ...............................................................................................Exit code 0xc0000409***Exception:   0.17 sec
LibreSSL3 RSA getter check failed at line 196
FATAL: abort() (SIGABRT) on thread 123600
    #0 0x00007ffee9261f18 libc.prx+0x41f18
    #1 0x00007ffee94505c1 libc.prx+0x2305c1
    #2 0x00000000013ff800
  stack return address candidates:
    [rsp+0x8] 0x00007ffee9262125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee9262110 libc.prx+0x42110
    [rsp+0x38] 0x00007fff178319a9 ucrtbase.dll+0xc19a9
    [rsp+0xb8] 0x00007fff17814ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe8] 0x00007ff6abbd181b guest_libressl3_rsa_getters_tests.exe+0x181b
    [rsp+0x128] 0x00007ff6abbdaa5a guest_libressl3_rsa_getters_tests.exe+0xaa5a
 897/7497 Test  #897: guest_libressl_bio_patched ................................................................................................Exit code 0xc0000409***Exception:   0.32 sec
[libc] unhandled exception 'St13runtime_error' thrown from 00007ff75bb0bc11
terminate called after throwing an instance of 'std::runtime_error'
  what():  failed to load patched BIO dependency: D:/a/AnyPS5/AnyPS5/build/core/libs/libs\libSceLibreSsl.prx
FATAL: abort() (SIGABRT) on thread 9292
    #0 0x00007ffee9261f18 libc.prx+0x41f18
    #1 0x00007ffee94505c1 libc.prx+0x2305c1
    #2 0x0000000000dff1c0
  stack return address candidates:
    [rsp+0x8] 0x00007ffee9262125 libc.prx+0x42125
    [rsp+0x28] 0x00007ffee9262110 libc.prx+0x42110
    [rsp+0x38] 0x00007fff178319a9 ucrtbase.dll+0xc19a9
    [rsp+0x98] 0x00007ff75bb0bc11 guest_libressl_bio_patched_tests.exe+0xbc11
    [rsp+0xb8] 0x00007fff17814ad1 ucrtbase.dll+0xa4ad1
    [rsp+0xe0] 0x00007ff75bb0bc11 guest_libressl_bio_patched_tests.exe+0xbc11
    [rsp+0xe8] 0x00007ffee935a402 libc.prx+0x13a402
    [rsp+0x138] 0x00007ffee935a3c0 libc.prx+0x13a3c0
    [rsp+0x148] 0x00007ffee93541ac libc.prx+0x1341ac
    [rsp+0x150] 0x00007ff75bb0bc11 guest_libressl_bio_patched_tests.exe+0xbc11
    [rsp+0x168] 0x00007
```
