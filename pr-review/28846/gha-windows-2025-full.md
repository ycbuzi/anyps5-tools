# #28846 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47267740415
head 125af9c269 merged into main 3f0f2f3f28 as e17b6a958d; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 1 in 638s, failed targets 1; run 1: 99% tests passed, 1 tests failed out of 7585; run 2: 99% tests passed, 1 tests failed out of 7585
failing on main too: none
new failures: guest_libressl3_pem_keys

## build errors
```
FAILED: [code=1] core/libs/prx/libSceLibreSsl3/CMakeFiles/guest_libressl3_pem_keys_tests.dir/tests/PemKeys.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DMBEDTLS_USER_CONFIG_FILE=\"D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceSsl/MbedConfig.hpp\" -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/mbedtls/include -ID:/a/AnyPS5/AnyPS5/3rdparty/mbedtls/3rdparty/p256-m -ID:/a/AnyPS5/AnyPS5/3rdparty/mbedtls/3rdparty/p256-m/p256-m -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceLibreSsl3/CMakeFiles/guest_libressl3_pem_keys_tests.dir/tests/PemKeys.cpp.obj -MF core\libs\prx\libSceLibreSsl3\CMakeFiles\guest_libressl3_pem_keys_tests.dir\tests\PemKeys.cpp.obj.d -o core/libs/prx/libSceLibreSsl3/CMakeFiles/guest_libressl3_pem_keys_tests.dir/tests/PemKeys.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceLibreSsl3/tests/PemKeys.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceLibreSsl3/tests/PemKeys.cpp: In function 'int main()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceLibreSsl3/tests/PemKeys.cpp:1774:41: error: overloaded function with no contextual type information
 1774 |         reinterpret_cast<void*>(HeapFree),
      |                                         ^
[7844/13032] Building CXX object core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_resourcerequestorigin_tests.dir/tests/ResourceRequestOrigin.cpp.obj
[7845/13032] Building CXX object core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_resourcerequestheaderfields_tests.dir/tests/ResourceRequestHeaderFields.cpp.obj
[7846/13032] Building CXX object core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_resourcerequestredirected_tests.dir/tests/ResourceRequestRedirected.cpp.obj
```

## failure output
```
5477/7585 Test #5496: guest_libressl3_pem_keys ..................................................................................................***Not Run   0.00 sec
          Start 5497: guest_libressl3_pkey_context_new_id
5478/7585 Test #5497: guest_libressl3_pkey_context_new_id .......................................................................................   Passed    0.03 sec
          Start 5498: guest_libressl3_x509v3_ext_d2i
5479/7585 Test #5498: guest_libressl3_x509v3_ext_d2i ............................................................................................   Passed    0.04 sec
          Start 5499: guest_libressl3_error_string_loaders
5480/7585 Test #5499: guest_libressl3_error_string_loaders ......................................................................................   Passed    0.03 sec
          Start 5500: guest_libressl3_error_printing
5481/7585 Test #5500: guest_libressl3_error_printing ............................................................................................   Passed    0.04 sec
          Start 5501: guest_libressl3_wycheproof_ecdh
5482/7585 Test #5487: guest_libressl3_wycheproof_rsa_oaep_misc_8192_sha256 ......................................................................   Passed    5.81 sec
          Start 5502: guest_libressl3_ssl_ctx_ciphersuites
5483/7585 Test #5502: guest_libressl3_ssl_ctx_ciphersuites ......................................................................................   Passed    0.04 sec
          Start 5503: guest_libressl3_ssl_ctx_chain_certs
5484/7585 Test #5503: guest_libressl3_ssl_ctx_chain_certs .......................................................................................   Passed    0.04 sec
          Start 5504: guest_libressl3_x509_crl
5485/7585 Test #5504: guest_libressl3_x509_crl ..................................................................................................   Passed    0.04 sec
          Start 5505: guest_libressl3_x509v3_ext_conf_nid
5486/7585 Test #5505: guest_libressl3_x509v3_ext_conf_nid .......................................................................................   Passed    0.04 sec
          Start 5506: guest_libressl3_ssl_session_der
5487/7585 Test #5488: guest_libressl3_wycheproof_rsa_oaep_misc_8192_sha384 ......................................................................   Passed    5.78 sec
          Start 5507: guest_libressl3_x509_sign
5488/7585 Test #5506: guest_libressl3_ssl_session_der ...........................................................................................   Passed    0.04 sec
          Start 5508: guest_libressl3_x509_store_load_locations
5489/7585 Test #5508: guest_libressl3_x509_store_load_locations .................................................................................   Passed    0.06 sec
          Start 5509: guest_libressl3_wycheproof_aes_gcm
--
   1/7585 Test #5496: guest_libressl3_pem_keys ..................................................................................................***Not Run   0.00 sec
          Start  970: public_headers
   2/7585 Test  #970: public_headers ............................................................................................................   Passed    6.27 sec
          Start 3311: agc_driver_pm4_replay
          Start 4083: agc_shader_replay_requests
          Start 7020: guest_file_vector
          Start 4417: guest_ces_wide
   3/7585 Test #4083: agc_shader_replay_requests ................................................................................................   Passed    0.02 sec
          Start 4418: guest_ces_wide_module
   4/7585 Test #3311: agc_driver_pm4_replay .....................................................................................................   Passed    0.25 sec
          Start 4413: guest_ces_unicode
   5/7585 Test #4413: guest_ces_unicode .........................................................................................................   Passed   31.16 sec
          Start 4414: guest_ces_unicode_module
```
