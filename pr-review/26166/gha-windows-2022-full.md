# #26166 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45164743204
head de71744cc4 merged into main aa11bb9111 as 3c7eba732e; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 1 in 911s, failed targets 3; run 1: 96% tests passed, 280 tests failed out of 6792; run 2: 96% tests passed, 280 tests failed out of 6792
failing on main too: guest_cpu_time_clocks video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: guest_freetype_memory_allocation guest_freetype_memory_allocation_nid guest_freetype_memory_record guest_freetype_memory_record_nid guest_freetype_module_properties guest_freetype_module_properties_nid guest_freetype_postscript_info guest_freetype_postscript_info_nid guest_freetype_postscript_private guest_freetype_postscript_private_nid guest_freetype_stroker_outputs guest_freetype_stroker_outputs_nid guest_legacy_freetype_metadata guest_legacy_freetype_metadata_nid guest_libressl3_ecdsa_sig guest_libressl3_rsa_getters guest_libressl_protocol guest_libressl_protocol_nid guest_nkwebkit_dates guest_nkwebkit_numbers guest_nkwebkit_urls guest_wtf_data_log guest_wtf_data_log_install_first guest_wtf_data_log_install_null net_ipv6only_patched net_reuseport_patched nkwebkit_accessibilityobjectproperties nkwebkit_accessibilityobjectroles nkwebkit_affinetransformblend nkwebkit_affinetransformconstructinverse nkwebkit_affinetransformguestpointers nkwebkit_applicationcachemanager nkwebkit_argumentreturn nkwebkit_authenticationchallenge nkwebkit_base nkwebkit_basicfilteroperations nkwebkit_bidicontext nkwebkit_blobdatafilereference nkwebkit_blobdataitem nkwebkit_bmallocfreelist nkwebkit_bmallocisoheap nkwebkit_bmalloclargezeroed nkwebkit_bundleframeattributes nkwebkit_bundleinspector nkwebkit_bundlepageapplicationcache nkwebkit_bundlepagestate nkwebkit_bundlescriptworld nkwebkit_cachecontrol nkwebkit_colortextstream nkwebkit_concurrentptrhashset nkwebkit_config nkwebkit_connection nkwebkit_constants nkwebkit_contenttype nkwebkit_contenttypevalidation nkwebkit_contextprocesslifecycle nkwebkit_contextprocesssettings nkwebkit_contextsettings nkwebkit_contexttermination nkwebkit_contexturlschemes nkwebkit_cookiechangeobservers nkwebkit_cookieutil nkwebkit_credentialbase nkwebkit_crossoriginaccesscontrolcheckdisabler nkwebkit_crossoriginrequest nkwebkit_crossthreadtaskhandler nkwebkit_customheaderfields nkwebkit_delegatingexports nkwebkit_deprecatedglobalsettings nkwebkit_diagnosticloggingkeys nkwebkit_displaylistnativeimage nkwebkit_displayliststateitems nkwebkit_dns nkwebkit_domcacheengine nkwebkit_doubletostringconverter nkwebkit_dovicodecparameters nkwebkit_dragimage nkwebkit_emptyloadererrors nkwebkit_emptyloaderlegacycallbacks nkwebkit_exceptiondata nkwebkit_fastbitvector nkwebkit_fieldgetters nkwebkit_fieldsetters nkwebkit_filteroperation nkwebkit_formdata nkwebkit_forwarding nkwebkit_fourcc nkwebkit_framepolicylistener nkwebkit_frameviewviewportmath nkwebkit_glcontextextensions nkwebkit_graphemeclusters nkwebkit_hevccodecparameters nkwebkit_historyitem nkwebkit_historyitemurl nkwebkit_hittestlocation nkwebkit_htmlinteger nkwebkit_htmlspacetrim nkwebkit_httpheaderfield nkwebkit_httpheadermap nkwebkit_imeevent nkwebkit_inspector nkwebkit_inspectoragentregistry nkwebkit_inspectorbindingtraits nkwebkit_inspectorcallstack nkwebkit_inspectorcontentsearchutilities nkwebkit_inspectordispatchers nkwebkit_inspectorfrontendclientlocal nkwebkit_inspectorfrontendrouter nkwebkit_inspectoridentifiersfactory nkwebkit_inspectortarget nkwebkit_interfacebases nkwebkit_internalerror nkwebkit_isoboxaccessors nkwebkit_jsc nkwebkit_jscapibridge nkwebkit_jscbytecodecacheerror nkwebkit_jscclasscallbacks nkwebkit_jscclassprototype nkwebkit_jscconstructor nkwebkit_jscconstructorsubclass nkwebkit_jsccontextreleasedwhilerunning nkwebkit_jsccontextsmall nkwebkit_jscdumps nkwebkit_jscerrorinfo nkwebkit_jscfinalize nkwebkit_jscglobalclassrelease nkwebkit_jscglobalprototype nkwebkit_jscmakefunction nkwebkit_jscmakeobjects nkwebkit_jscmicrotasks nkwebkit_jscnullstaticfunction nkwebkit_jscobjectextensibility nkwebkit_jscobjectoutlivescontext nkwebkit_jscpersistencebridge nkwebkit_jscputreceiver nkwebkit_jscscriptthis nkwebkit_jscspeculatedtype nkwebkit_jscstackoverflow nkwebkit_jscterminationexception nkwebkit_jsctimelimit nkwebkit_jsctimelimitentries nkwebkit_jsctimelimitstate nkwebkit_jsctoprimitive nkwebkit_jsctypedarray nkwebkit_jscweak nkwebkit_jsonimpl nkwebkit_jsonobject nkwebkit_jsonwriterescapes nkwebkit_keyeddecodergeneric nkwebkit_legacyprotectionspacebase nkwebkit_legacyschemeregistryqueries nkwebkit_libwebrtcprovider nkwebkit_localizedstrings nkwebkit_mainthread nkwebkit_markingconstraint nkwebkit_mediatime nkwebkit_mediatimeguestpointers nkwebkit_messagelistener nkwebkit_mimetyperegistry nkwebkit_mockmediadevices nkwebkit_moduletailcalls nkwebkit_navigationhelpers nkwebkit_nodetraversal nkwebkit_noops nkwebkit_opaquejsstring nkwebkit_pagecontentextract nkwebkit_pagelayout nkwebkit_pagenavigation nkwebkit_pagepointerlock nkwebkit_pageprocesscontrols nkwebkit_pagerubberbanding nkwebkit_pagestate nkwebkit_pagetesting nkwebkit_pagevisitedlinks nkwebkit_pagezoom nkwebkit_palcryptodigest nkwebkit_palfilesizeformatter nkwebkit_palsessionid nkwebkit_parallelenvironment nkwebkit_parsedcontentrange nkwebkit_parsedcontenttype nkwebkit_perspectivetransformoperation nkwebkit_preferences nkwebkit_presentingapplicationpid nkwebkit_processwarming nkwebkit_propertydescriptor nkwebkit_propertydescriptorguestpointers nkwebkit_protocallframe nkwebkit_publicsuffix nkwebkit_qualifiedname nkwebkit_regiongeometry nkwebkit_regionguestpointers nkwebkit_resourcecachemanager nkwebkit_resourcerequest nkwebkit_resourcerequestauthorization nkwebkit_resourcerequestbaseops nkwebkit_resourcerequestcontenttype nkwebkit_resourcerequestheaderfields nkwebkit_resourcerequestorigin nkwebkit_resourcerequestunconditional nkwebkit_resourceresponse nkwebkit_roundedrectregion nkwebkit_scriptexecutablelines nkwebkit_scrollablearea nkwebkit_scrollbarvalue nkwebkit_securityorigin nkwebkit_securityoriginfromstring nkwebkit_securitypolicy nkwebkit_serializedcryptokeywrap nkwebkit_sessioncookieisolation nkwebkit_sessioncookies nkwebkit_settingsbasedefaults nkwebkit_sha1 nkwebkit_smartreplace nkwebkit_sqlitedatabase nkwebkit_sqlitedatabasetracker nkwebkit_sqlitefilesystemdatabase nkwebkit_storagemap nkwebkit_svgpathstringbuilder nkwebkit_symbolset nkwebkit_trackprivatebase nkwebkit_translatetransformoperation nkwebkit_urldecomposition nkwebkit_usercontentextensionstore nkwebkit_usercontenturlpatternhosts nkwebkit_usergesturestate nkwebkit_usermediapermissionrequest nkwebkit_varyingrequestheaders nkwebkit_vpcodec nkwebkit_webcorecolorserialization nkwebkit_webcorecolorspaces nkwebkit_webcorecursor nkwebkit_webcoredump nkwebkit_webcoreenclosingrect nkwebkit_webcoregeometry nkwebkit_webcorehelpers nkwebkit_webcoreisotexthittest nkwebkit_webcorelayout nkwebkit_webcorepagestrings nkwebkit_webcoreparsers nkwebkit_webcoreprocess nkwebkit_webcoreprocessidentifier nkwebkit_webcoreprocessswitches nkwebkit_webcoreprotectionspacebase nkwebkit_webcoreregistrationslots nkwebkit_webcorestatichelpers nkwebkit_webcoreuseragent nkwebkit_webcorevaluehelpers nkwebkit_webcorevelocitydata nkwebkit_webcoreviewport nkwebkit_wtf nkwebkit_wtfabouturls nkwebkit_wtfassert nkwebkit_wtfbacktraceguestpointers nkwebkit_wtfbitvector nkwebkit_wtfcallonmain nkwebkit_wtfcputime nkwebkit_wtflanguage nkwebkit_wtflogger nkwebkit_wtfmediatimerangejson nkwebkit_wtfplatformdefaults nkwebkit_wtfreportstandarderror nkwebkit_wtfstringargumentguestpointers nkwebkit_wtfstringdump nkwebkit_wtftext nkwebkit_wtfthreading nkwebkit_wtftimedump nkwebkit_wtftimeguestpointers nkwebkit_wtfurlescape nkwebkit_wtfurlparser nkwebkit_wtfurlsetters nkwebkit_wtfvalues nkwebkit_wtfwhitespace nkwebkit_wtfyarrsymbol nkwebkit_yarrregularexpression patched_libraries windows_import_identity

## build errors
```
FAILED: [code=1] core/libs/prx/libSceNKWebKit/CMakeFiles/libSceNKWebKit.dir/src/BundlePageApplicationCache.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DU_STATIC_IMPLEMENTATION -DlibSceNKWebKit_EXPORTS -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/quickjs -ID:/a/AnyPS5/AnyPS5/3rdparty/libpsl/include -ID:/a/AnyPS5/AnyPS5/build/3rdparty/libpsl -isystem D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -include D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/HostStandardStreams.hpp -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceNKWebKit/CMakeFiles/libSceNKWebKit.dir/src/BundlePageApplicationCache.cpp.obj -MF core\libs\prx\libSceNKWebKit\CMakeFiles\libSceNKWebKit.dir\src\BundlePageApplicationCache.cpp.obj.d -o core/libs/prx/libSceNKWebKit/CMakeFiles/libSceNKWebKit.dir/src/BundlePageApplicationCache.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp: In function 'void WKBundlePageClearApplicationCacheForOrigin(const void*, const void*)':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp:18:46: error: 'class NKWebKit::String' has no member named 'value'
   18 |     page->appCacheOriginQuotas.erase(origin->value);
      |                                              ^~~~~
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp:19:45: error: 'class NKWebKit::String' has no member named 'value'
   19 |     page->appCacheOriginUsage.erase(origin->value);
      |                                             ^~~~~
--
FAILED: [code=1] core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_bundlepageapplicationcache_tests.dir/tests/BundlePageApplicationCache.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_bundlepageapplicationcache_tests.dir/tests/BundlePageApplicationCache.cpp.obj -MF core\libs\prx\libSceNKWebKit\CMakeFiles\nkwebkit_bundlepageapplicationcache_tests.dir\tests\BundlePageApplicationCache.cpp.obj.d -o core/libs/prx/libSceNKWebKit/CMakeFiles/nkwebkit_bundlepageapplicationcache_tests.dir/tests/BundlePageApplicationCache.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/tests/BundlePageApplicationCache.cpp
In file included from D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/Types.hpp:3,
                 from D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/tests/BundlePageApplicationCache.cpp:3:
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/Object.hpp: In instantiation of 'NKWebKit::Retained<T> NKWebKit::Make(Arguments&& ...) [with T = String; Arguments = {const char (&)[20]}]':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/tests/BundlePageApplicationCache.cpp:36:52:   required from here
   36 |     auto origin1 = NKWebKit::Make<NKWebKit::String>("https://example.com");
      |                    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/Object.hpp:211:31: error: no matching function for call to 'NKWebKit::String::String(const char [20])'
--
FAILED: [code=1] core/libs/prx/libSceNKWebKit/CMakeFiles/libSceNKWebKit.dir/src/BundlePageApplicationCache.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DU_STATIC_IMPLEMENTATION -DlibSceNKWebKit_EXPORTS -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/quickjs -ID:/a/AnyPS5/AnyPS5/3rdparty/libpsl/include -ID:/a/AnyPS5/AnyPS5/build/3rdparty/libpsl -isystem D:/a/AnyPS5/AnyPS5/3rdparty/icu/icu4c/source/common -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -include D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/HostStandardStreams.hpp -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceNKWebKit/CMakeFiles/libSceNKWebKit.dir/src/BundlePageApplicationCache.cpp.obj -MF core\libs\prx\libSceNKWebKit\CMakeFiles\libSceNKWebKit.dir\src\BundlePageApplicationCache.cpp.obj.d -o core/libs/prx/libSceNKWebKit/CMakeFiles/libSceNKWebKit.dir/src/BundlePageApplicationCache.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp: In function 'void WKBundlePageClearApplicationCacheForOrigin(const void*, const void*)':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp:18:46: error: 'class NKWebKit::String' has no member named 'value'
   18 |     page->appCacheOriginQuotas.erase(origin->value);
      |                                              ^~~~~
D:/a/AnyPS5/AnyPS5/core/libs/prx/libSceNKWebKit/src/BundlePageApplicationCache.cpp:19:45: error: 'class NKWebKit::String' has no member named 'value'
   19 |     page->appCacheOriginUsage.erase(origin->value);
      |                                             ^~~~~
```

## failure output
```
6038/6792 Test #6051: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   1.67 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 502 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff787f318e0 arg=0000000000000000 self=0000000000d8c060
FATAL: abort() (SIGABRT) on thread 7264
    #0 0x00007fffe80b1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007fffe80b1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff8090e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80954bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80954cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff787f338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff80bb32550 ntdll.dll+0x52550
    [rsp+0x288] 0x00007ff787f3176b guest_cpu_time_clocks_tests.exe+0x176b
    [rsp+0x298] 0x00007ff787f31da8 guest_cpu_time_clocks_tests.exe+0x1da8
    [rsp+0x2c8] 0x00007ff787f313ba guest_cpu_time_clocks_tests.exe+0x13ba
    [rsp+0x368] 0x00007ff787f31080 guest_cpu_time_clocks_tests.exe+0x1080
    [rsp+0x3a8] 0x00007ff80a504f80 KERNEL32.DLL+0x14f80
    [rsp+0x3d8] 0x00007ff80bb5edcb ntdll.dll+0x7edcb
  all threads:
  thread 2888 '': rip 0x00007ff80bb83ec4 ntdll.dll+0xa3ec4 rsp 0x000000000106f798 rbp 0x0000000000000000
    stack return address candidates:
      0x00007ff80baeb77f ntdll.dll+0xb77f
      0x00007ff80a504f80 KERNEL32.DLL+0x14f80
      0x00007ff80bb5edcb ntdll.dll+0x7edcb
  thread 5204 '': rip 0x00007ff80bb83ec4 ntdll.dll+0xa3ec4 rsp 0x000000000146f888 rbp 0x0000000000000000
--
 282/6792 Test #6051: guest_cpu_time_clocks .....................................................................................................Exit code 0xc0000409***Exception:   0.90 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 488 us late)
[src/HostCpu.cpp:220 operator()] host CPU Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, PREFETCHW, OS AVX state (XCR0); lacks SSE4A, CLZERO
[src/Thread.cpp:1011 RunThread] RunThread entry=0x7ff787f318e0 arg=0000000000000000 self=00000000015ada20
FATAL: abort() (SIGABRT) on thread 70344
    #0 0x00007fffe80b1518 libc.prx+0x41518
  stack return address candidates:
    [rsp+0x8] 0x00007fffe80b1725 libc.prx+0x41725
    [rsp+0x28] 0x00007ff8090e402b KERNELBASE.dll+0x5402b
    [rsp+0x38] 0x00007ff80954bb04 ucrtbase.dll+0x7bb04
    [rsp+0xb8] 0x00007ff80954cad1 ucrtbase.dll+0x7cad1
    [rsp+0xe8] 0x00007ff787f338d9 guest_cpu_time_clocks_tests.exe+0x38d9
    [rsp+0x108] 0x00007ff80bb32550 ntdll.dll+0x52550
4037/6792 Test #4052: guest_freetype_memory_allocation ..........................................................................................***Not Run   0.00 sec
          Start 4053: guest_freetype_memory_allocation_nid
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Debug/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/MinSizeRel/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/RelWithDebInfo/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/RelWithDebInfo/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Deployment/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Deployment/guest_freetype_memory_allocation_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Development/guest_freetype_memory_allocation_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Development/guest_freetype_memory_allocation_tests.exe.exe
Unable to find executable: D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
4038/6792 Test #4053: guest_freetype_memory_allocation_nid ......................................................................................***Not Run   0.00 sec
          Start 4054: guest_freetype_stroker_outputs
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
Looked in the following places:
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_stroker_outputs_tests.exe.exe
D:/a/AnyPS5/AnyPS5/build/tests/nostage/Release/guest_freetype_stroker_outputs_tests.exe
--
  15/6792 Test #4052: guest_freetype_memory_allocation ..........................................................................................***Not Run   0.00 sec
          Start 4053: guest_freetype_memory_allocation_nid
Could not find executable D:/a/AnyPS5/AnyPS5/build/tests/nostage/guest_freetype_memory_allocation_tests.exe
Looked in the following places:
D:/a/AnyPS5/
```
