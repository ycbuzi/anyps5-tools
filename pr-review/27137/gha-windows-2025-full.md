# #27137 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45567747918
head 620aa928a9 merged into main bdd2c6fa94 as a61dfd8d6b; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 1 in 3050s, failed targets 1; run 1: 99% tests passed, 1 tests failed out of 6977; run 2: 99% tests passed, 1 tests failed out of 6977
failing on main too: none
new failures: guest_vorbis_dec

## build errors
```
FAILED: [code=1] core/libs/prx/libSceVorbisDec/CMakeFiles/guest_vorbis_dec_tests.dir/__/__/tests/GuestVorbisDec.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -DOV_EXCLUDE_STATIC_CALLBACKS -ID:/a/AnyPS5/AnyPS5/core/libs -ID:/a/AnyPS5/AnyPS5/3rdparty/vorbis/include -ID:/a/AnyPS5/AnyPS5/3rdparty/ogg/include -ID:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceVorbisDec/ogg/include -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -fzero-init-padding-bits=all -MD -MT core/libs/prx/libSceVorbisDec/CMakeFiles/guest_vorbis_dec_tests.dir/__/__/tests/GuestVorbisDec.cpp.obj -MF core\libs\prx\libSceVorbisDec\CMakeFiles\guest_vorbis_dec_tests.dir\__\__\tests\GuestVorbisDec.cpp.obj.d -o core/libs/prx/libSceVorbisDec/CMakeFiles/guest_vorbis_dec_tests.dir/__/__/tests/GuestVorbisDec.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp
D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp: In destructor '{anonymous}::TestGuestPointers(const std::vector<unsigned char>&)::HookGuard::~HookGuard()':
D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp:730:13: error: 'GuestArenaSetHostReadHook_nid_no_patch' was not declared in this scope; did you mean 'GuestArena::GuestArenaSetHostReadHook_nid_no_patch'?
  730 |             GuestArenaSetHostReadHook_nid_no_patch(nullptr);
      |             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
      |             GuestArena::GuestArenaSetHostReadHook_nid_no_patch
In file included from D:/a/AnyPS5/AnyPS5/core/libs/tests/GuestVorbisDec.cpp:4:
D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/GuestArena.hpp:105:6: note: 'GuestArena::GuestArenaSetHostReadHook_nid_no_patch' declared here
```

## failure output
```
5979/6977 Test #5994: guest_vorbis_dec ..........................................................................................................***Not Run   0.00 sec
          Start 5995: guest_vr_hand
5980/6977 Test #5993: guest_voice_qos_app_type_0x10000000 .......................................................................................   Passed    0.04 sec
          Start 5996: guest_vr_service_dialog
5981/6977 Test #5995: guest_vr_hand .............................................................................................................   Passed    0.03 sec
          Start 5997: guest_vr_setup_dialog
5982/6977 Test #5996: guest_vr_service_dialog ...................................................................................................   Passed    0.03 sec
          Start 5998: guest_vr_tracker2
5983/6977 Test #5997: guest_vr_setup_dialog .....................................................................................................   Passed    0.03 sec
          Start 5999: guest_vr_tracker2_unnamed
5984/6977 Test #5999: guest_vr_tracker2_unnamed .................................................................................................   Passed    0.04 sec
          Start 6000: guest_web_browser_dialog
5985/6977 Test #6000: guest_web_browser_dialog ..................................................................................................   Passed    0.05 sec
          Start 6001: guest_web_browser_dialog_cookies
5986/6977 Test #6001: guest_web_browser_dialog_cookies ..........................................................................................   Passed    0.04 sec
          Start 6002: guest_webrtc
5987/6977 Test #6002: guest_webrtc ..............................................................................................................   Passed    0.04 sec
          Start 6003: guest_wk_font_config
5988/6977 Test #6003: guest_wk_font_config ......................................................................................................   Passed    0.03 sec
          Start 6004: xml_dom_parser
5989/6977 Test #6004: xml_dom_parser ............................................................................................................   Passed    0.03 sec
          Start 6005: xml_dom_reader
5990/6977 Test #6005: xml_dom_reader ............................................................................................................   Passed    0.02 sec
          Start 6006: guest_xml_document
5991/6977 Test #6006: guest_xml_document ........................................................................................................   Passed    0.03 sec
          Start 6007: guest_xml_document_builder
--
   1/6977 Test #5994: guest_vorbis_dec ..........................................................................................................***Not Run   0.00 sec
          Start  949: public_headers
   2/6977 Test  #949: public_headers ............................................................................................................   Passed   10.75 sec
          Start 3029: agc_driver_pm4_replay
          Start 3677: agc_shader_replay_requests
          Start 3989: guest_ces_wide_module
          Start 3988: guest_ces_wide
   3/6977 Test #3677: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start  235: rebase_verify_shard_2
   4/6977 Test #3029: agc_driver_pm4_replay .....................................................................................................   Passed    0.42 sec
          Start  233: rebase_verify
   5/6977 Test  #235: rebase_verify_shard_2 .....................................................................................................   Passed   28.70 sec
          Start  223: test_registration
```
