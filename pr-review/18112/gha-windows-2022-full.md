# #18112 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45490598303
head d010d93b4f merged into main 8203ed4a84 as 13ea896a40; runner win22 20261116.370.1; WinLibs GCC 15.2.0
build rc 1 in 2926s, failed targets 2; run 1: 92% tests passed, 571 tests failed out of 6953; run 2: 92% tests passed, 572 tests failed out of 6953
failing on main too: guest_cpu_time_clocks guest_icu_utf_conversions video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: avplayer_http_patched_modules exec_arguments exec_sys_ve_arguments exec_sys_vpe_arguments gnm_default_state_200 gnm_driver_compute_queue gnm_driver_packets gnm_driver_submit_wait gnm_shader_writers guest_audio3d_parameters guest_audio3d_port guest_audio3d_report_guest guest_audio3d_speaker_array guest_audio_in_capture guest_audio_in_device_id_open_bounds guest_audio_in_errors guest_audio_in_no_device guest_audio_in_ps4_open guest_audio_in_status_reroute_shared_bounds guest_audio_in_vmic_miclevel_bounds guest_avplayer guest_avplayer_callback_close guest_avplayer_http guest_avplayer_native guest_avplayer_native_printf guest_avplayer_paused_first_video guest_avplayer_ps4_process guest_avplayer_trick_speed guest_content_export guest_content_search guest_fnmatch guest_fnmatch_period_boundary guest_font_gs_gnm guest_freetype_memory_allocation guest_freetype_memory_allocation_nid guest_freetype_memory_record guest_freetype_memory_record_nid guest_freetype_module_properties guest_freetype_module_properties_nid guest_freetype_postscript_info guest_freetype_postscript_info_nid guest_freetype_postscript_private guest_freetype_postscript_private_nid guest_freetype_stroker_outputs guest_freetype_stroker_outputs_nid guest_getlogin guest_gnm_draw_neo_base guest_gnm_draw_neo_json guest_gnm_draw_neo_neo guest_gnm_draw_neo_none guest_gnm_draw_normal_base guest_gnm_draw_normal_json guest_gnm_draw_normal_neo guest_gnm_draw_normal_none guest_gnm_driver guest_gnm_driver_init_modes guest_gnm_eq_event_type guest_gnm_vgt_neo_base guest_gnm_vgt_neo_neo guest_gnm_vgt_normal_base guest_gnm_vgt_normal_json guest_gnm_vgt_normal_neo guest_gnm_vgt_normal_none guest_http2 guest_http2_auth_status guest_http2_cookies guest_http2_dns_first guest_http2_early_response guest_http2_guest_pointers guest_http2_gzip_content_length guest_http2_gzip_default guest_http2_gzip_headers guest_http2_gzip_members guest_http2_http1 guest_http2_http1_cookies guest_http2_http1_gzip guest_http2_offline_async guest_http2_offline_declared_length guest_http2_offline_queued guest_http2_offline_sync guest_http2_options guest_http2_redirects guest_http2_ssl_callbacks guest_http2_strip_gzip_headers guest_http2_system_roots guest_http2_teardown guest_http2_transport guest_kernel_login_bounds guest_kernel_mapper_export_parity guest_kernel_mapper_export_parity_patched guest_kernel_sys guest_kernel_sys_adjtime guest_kernel_sys_aio guest_kernel_sys_app_category guest_kernel_sys_barrier guest_kernel_sys_console_identity guest_kernel_sys_constant_unknowns guest_kernel_sys_constants guest_kernel_sys_cpumode guest_kernel_sys_development_mode guest_kernel_sys_dup guest_kernel_sys_execve guest_kernel_sys_execvpe guest_kernel_sys_kld guest_kernel_sys_ksem guest_kernel_sys_ktimer guest_kernel_sys_ktimer_exit_armed guest_kernel_sys_ktimer_exit_deleted guest_kernel_sys_login guest_kernel_sys_lwfs guest_kernel_sys_module_internal guest_kernel_sys_mqueue guest_kernel_sys_named_object guest_kernel_sys_nanosleep guest_kernel_sys_neo_mode guest_kernel_sys_normalize_path guest_kernel_sys_paths_futimesat guest_kernel_sys_paths_futimesat_patched guest_kernel_sys_paths_readlink_limits guest_kernel_sys_paths_readlink_limits_patched guest_kernel_sys_paths_readlinkat_limits guest_kernel_sys_paths_readlinkat_limits_patched guest_kernel_sys_paths_statfs guest_kernel_sys_paths_statfs_patched guest_kernel_sys_paths_symlinkat guest_kernel_sys_paths_symlinkat_errors guest_kernel_sys_paths_symlinkat_errors_patched guest_kernel_sys_paths_symlinkat_patched guest_kernel_sys_pselect guest_kernel_sys_pthread guest_kernel_sys_pthread_np_attr guest_kernel_sys_pthread_np_kind guest_kernel_sys_pthread_np_rwlockattr guest_kernel_sys_pthread_np_stack guest_kernel_sys_pwrite guest_kernel_sys_pwrite_patched guest_kernel_sys_revoke guest_kernel_sys_sdk_version guest_kernel_sys_substituted_drive guest_kernel_sys_swapcontext guest_kernel_sys_thread_defaults guest_kernel_sys_thread_name guest_kernel_sys_threads_main guest_kernel_sys_threads_main_patched guest_kernel_sys_upd_version guest_kernel_sys_uuid guest_kernel_sys_vm_map_timestamp guest_kernel_sys_wait__wait4 guest_kernel_sys_wait__wait4_patched guest_kernel_sys_wait_wait3 guest_kernel_sys_wait_wait3_patched guest_kernel_sys_wait_wait4 guest_kernel_sys_wait_wait4_patched guest_kernel_timer_gettime_bounds guest_kernel_web_forwards guest_legacy_freetype_metadata guest_legacy_freetype_metadata_nid guest_libressl3_ecdsa_sig guest_libressl3_rsa_getters guest_libressl_protocol guest_libressl_protocol_nid guest_memory_pool_stats guest_nkwebkit_dates guest_nkwebkit_numbers guest_nkwebkit_urls guest_offline_imports guest_posix_filesystem guest_posix_filesystem_protected_mkostemp_boundary_nul guest_posix_filesystem_protected_mkostemp_fixed_read_only guest_posix_filesystem_protected_mkostemp_length_bound guest_posix_filesystem_protected_mkostemp_prefix_read_only guest_posix_filesystem_protected_mkostemp_read_only guest_posix_filesystem_protected_mkostemp_suffix_straddle guest_posix_filesystem_protected_mkostemp_unreadable_tail guest_posix_filesystem_protected_mkstemp_boundary_nul guest_posix_filesystem_protected_mkstemp_fixed_read_only guest_posix_filesystem_protected_mkstemp_length_bound guest_posix_filesystem_protected_mkstemp_prefix_read_only guest_posix_filesystem_protected_mkstemp_read_only guest_posix_filesystem_protected_mkstemp_suffix_straddle guest_posix_filesystem_protected_mkstemp_unreadable_tail guest_posix_getpwent guest_posix_getpwuid guest_posix_nftw guest_posix_random guest_posix_thread_name guest_posix_times guest_posix_wrap guest_pthread_create_suspended guest_raw_resolver guest_resolver guest_resolver_access guest_resolver_socket_types guest_sched_priority guest_sdec_destroy guest_sdec_query_memory2 guest_sdec_version guest_service_database guest_strings guest_timed_join_import_libkernel_sys guest_timed_join_import_libkernel_web guest_ubsan_cfi guest_video_out_buffer_attr guest_video_out_buffer_attribute_option_bounds guest_video_out_color_space guest_video_out_current_output_mode guest_video_out_device_capability guest_video_out_event_id guest_video_out_firmware_answers guest_video_out_flip_event_codes guest_video_out_flip_master_bounds guest_video_out_flip_rate guest_video_out_flip_rate_vrr_peg_bounds guest_video_out_hdr guest_video_out_high_frame_rate guest_video_out_host_resolution_disabled guest_video_out_host_resolution_four_k guest_video_out_host_resolution_height_only guest_video_out_host_resolution_limit guest_video_out_host_resolution_malformed guest_video_out_host_resolution_width_only guest_video_out_output_mode guest_video_out_output_mode_checks guest_video_out_resolution_status guest_video_out_set_mode_event guest_video_out_vblank_status guest_video_out_vrr_bounds guest_video_out_window_margins_bounds guest_video_out_wqhd_detection guest_video_out_wqhd_detection_no_vulkan guest_video_recording guest_video_recording_rest_status guest_wtf_data_log guest_wtf_data_log_install_first guest_wtf_data_log_install_null net_ipv6only_patched net_reuseport_patched nkwebkit_accessibilityobjectproperties nkwebkit_accessibilityobjectroles nkwebkit_adclickattribution nkwebkit_affinetransformblend nkwebkit_affinetransformconstructinverse nkwebkit_affinetransformguestpointers nkwebkit_applicationcachemanager nkwebkit_argumentreturn nkwebkit_authenticationchallenge nkwebkit_base nkwebkit_basicfilteroperations nkwebkit_bidicontext nkwebkit_blobdatafilereference nkwebkit_blobdataitem nkwebkit_bmallocfreelist nkwebkit_bmallocisoheap nkwebkit_bmalloclargezeroed nkwebkit_bundleframeattributes nkwebkit_bundleframecontent nkwebkit_bundleinspector nkwebkit_bundlememory nkwebkit_bundlepagefullscreen nkwebkit_bundlepageoverhang nkwebkit_bundlepagestate nkwebkit_bundlepagethreshold nkwebkit_bundlescriptworld nkwebkit_cachecontrol nkwebkit_colortextstream nkwebkit_concurrentptrhashset nkwebkit_config nkwebkit_connection nkwebkit_constants nkwebkit_contenttype nkwebkit_contenttypevalidation nkwebkit_contextprocesslifecycle nkwebkit_contextprocessmodel nkwebkit_contextprocesssettings nkwebkit_contextsettings nkwebkit_contexttermination nkwebkit_contexturlschemes nkwebkit_cookiechangeobservers nkwebkit_cookieutil nkwebkit_credentialbase nkwebkit_crossoriginaccesscontrolcheckdisabler nkwebkit_crossoriginaccessrequest nkwebkit_crossoriginrequest nkwebkit_crossoriginresponsecheck nkwebkit_crossthreadtaskhandler nkwebkit_customheaderfields nkwebkit_delegatingexports nkwebkit_deprecatedglobalsettings nkwebkit_devicemotiondata nkwebkit_diagnosticloggingkeys nkwebkit_displaylistnativeimage nkwebkit_displayliststateitems nkwebkit_dns nkwebkit_domcacheengine nkwebkit_doubletofixed nkwebkit_doubletostringconverter nkwebkit_dovicodecparameters nkwebkit_dragimage nkwebkit_emptyexports nkwebkit_emptyloadererrors nkwebkit_emptyloaderlegacycallbacks nkwebkit_exceptiondata nkwebkit_fastbitvector nkwebkit_fieldgetters nkwebkit_fieldsetters nkwebkit_filteroperation nkwebkit_formdata nkwebkit_forwarding nkwebkit_fourcc nkwebkit_frameinfo nkwebkit_framepolicylistener nkwebkit_frameviewviewportmath nkwebkit_geometrytextstreamdumps nkwebkit_glcontextextensions nkwebkit_graphemeclusters nkwebkit_hevccodecparameters nkwebkit_historyitem nkwebkit_historyitemurl nkwebkit_hittestlocation nkwebkit_htmlinteger nkwebkit_htmlspacetrim nkwebkit_httpheaderfield nkwebkit_httpheadermap nkwebkit_imeevent nkwebkit_inspector nkwebkit_inspectoragentregistry nkwebkit_inspectorbindingtraits nkwebkit_inspectorcallstack nkwebkit_inspectorcontentsearchregex nkwebkit_inspectorcontentsearchutilities nkwebkit_inspectordispatchers nkwebkit_inspectorfrontendclientlocal nkwebkit_inspectorfrontendrouter nkwebkit_inspectoridentifiersfactory nkwebkit_inspectortarget nkwebkit_interfacebases nkwebkit_internalerror nkwebkit_isoboxaccessors nkwebkit_jsc nkwebkit_jscapibridge nkwebkit_jscbytecodecacheerror nkwebkit_jscclasscallbacks nkwebkit_jscclassprototype nkwebkit_jscconsole nkwebkit_jscconstructor nkwebkit_jscconstructorsubclass nkwebkit_jsccontextreleasedwhilerunning nkwebkit_jsccontextsmall nkwebkit_jscdateparsing nkwebkit_jscdateparsing_eu_zone nkwebkit_jscdateparsing_us_zone nkwebkit_jscdumps nkwebkit_jscerrorinfo nkwebkit_jscfinalize nkwebkit_jscglobalclassrelease nkwebkit_jscglobalprototype nkwebkit_jscmakefunction nkwebkit_jscmakeobjects nkwebkit_jscmicrotasks nkwebkit_jscnullstaticfunction nkwebkit_jscobjectextensibility nkwebkit_jscobjectoutlivescontext nkwebkit_jscpersistencebridge nkwebkit_jscpropertyattributes nkwebkit_jscputreceiver nkwebkit_jscscriptthis nkwebkit_jscspeculatedtype nkwebkit_jscstackoverflow nkwebkit_jscstringconversion nkwebkit_jscterminationexception nkwebkit_jsctextbridge nkwebkit_jsctimelimit nkwebkit_jsctimelimitentries nkwebkit_jsctimelimitstate nkwebkit_jsctoprimitive nkwebkit_jsctypedarray nkwebkit_jscurlbridge nkwebkit_jscweak nkwebkit_jsonimpl nkwebkit_jsonobject nkwebkit_jsonwriterescapes nkwebkit_keyeddecodergeneric nkwebkit_legacyprotectionspacebase nkwebkit_legacyschemeregistryqueries nkwebkit_legacysecurityorigintuple nkwebkit_legacysqlitefilesystem nkwebkit_libwebrtcprovider nkwebkit_localizedstrings nkwebkit_mainthread nkwebkit_markingconstraint nkwebkit_mediatime nkwebkit_mediatimeguestpointers nkwebkit_messagelistener nkwebkit_mimetyperegistry nkwebkit_mockmediadevices nkwebkit_moduletailcalls nkwebkit_navigationhelpers nkwebkit_nicosiascene nkwebkit_nodetraversal nkwebkit_noops nkwebkit_opaquejsstring nkwebkit_pagecontentextract nkwebkit_pagelayout nkwebkit_pagemedia nkwebkit_pagenavigation nkwebkit_pagepointerlock nkwebkit_pageprocesscontrols nkwebkit_pagerubberbanding nkwebkit_pagestate nkwebkit_pagetesting nkwebkit_pagevisitedlinks nkwebkit_pagezoom nkwebkit_palcryptodigest nkwebkit_palfilesizeformatter nkwebkit_palsessionid nkwebkit_parallelenvironment nkwebkit_parsedcontentrange nkwebkit_parsedcontenttype nkwebkit_pasteboard nkwebkit_perspectivetransformoperation nkwebkit_plugininformation nkwebkit_preferences nkwebkit_presentingapplicationpid nkwebkit_processwarming nkwebkit_propertydescriptor nkwebkit_propertydescriptorguestpointers nkwebkit_protocallframe nkwebkit_proxyserver nkwebkit_publicsuffix nkwebkit_qualifiedname nkwebkit_regiongeometry nkwebkit_regionguestpointers nkwebkit_resourcecachemanager nkwebkit_resourcerequest nkwebkit_resourcerequestauthorization nkwebkit_resourcerequestbaseops nkwebkit_resourcerequestcontenttype nkwebkit_resourcerequestheaderfields nkwebkit_resourcerequestorigin nkwebkit_resourcerequestredirected nkwebkit_resourcerequestunconditional nkwebkit_resourceresponse nkwebkit_roundedrectregion nkwebkit_scriptexecutablelines nkwebkit_scrollablearea nkwebkit_scrollbarvalue nkwebkit_securityorigin nkwebkit_securityorigindataequality nkwebkit_securityoriginfromstring nkwebkit_securitypolicy nkwebkit_serializedcryptokeywrap nkwebkit_sessioncookieisolation nkwebkit_sessioncookies nkwebkit_settingsbase nkwebkit_settingsbasedefaults nkwebkit_sha1 nkwebkit_smartreplace nkwebkit_sqlitedatabase nkwebkit_sqlitedatabasetracker nkwebkit_sqlitefilesystemdatabase nkwebkit_storagemap nkwebkit_svgpathstringbuilder nkwebkit_symbolset nkwebkit_tiledbackingstore nkwebkit_trackprivatebase nkwebkit_translatetransformoperation nkwebkit_urldecomposition nkwebkit_usercontentextensionstore nkwebkit_usercontenturlpatternhosts nkwebkit_usergesturestate nkwebkit_usermediapermissionrequest nkwebkit_varyingrequestheaders nkwebkit_vpcodec nkwebkit_webcorecolorserialization nkwebkit_webcorecolorspaces nkwebkit_webcorecursor nkwebkit_webcoredump nkwebkit_webcoreenclosingrect nkwebkit_webcoregeometry nkwebkit_webcorehelpers nkwebkit_webcoreisotexthittest nkwebkit_webcorelayout nkwebkit_webcorepagestrings nkwebkit_webcoreparsers nkwebkit_webcoreprocess nkwebkit_webcoreprocessidentifier nkwebkit_webcoreprocessswitches nkwebkit_webcoreprotectionspacebase nkwebkit_webcoreregistrationslots nkwebkit_webcorestatichelpers nkwebkit_webcoreuseragent nkwebkit_webcorevaluehelpers nkwebkit_webcorevelocitydata nkwebkit_webcoreviewport nkwebkit_websocketframe nkwebkit_wtf nkwebkit_wtfabouturls nkwebkit_wtfassert nkwebkit_wtfbacktraceguestpointers nkwebkit_wtfbitvector nkwebkit_wtfcallonmain nkwebkit_wtfcputime nkwebkit_wtffilesystemlinks nkwebkit_wtflanguage nkwebkit_wtflogger nkwebkit_wtfmediatimerangejson nkwebkit_wtfplatformdefaults nkwebkit_wtfreportstandarderror nkwebkit_wtfstringargumentguestpointers nkwebkit_wtfstringdump nkwebkit_wtftext nkwebkit_wtfthreading nkwebkit_wtftimedump nkwebkit_wtftimeguestpointers nkwebkit_wtfurlescape nkwebkit_wtfurlparser nkwebkit_wtfurlsetters nkwebkit_wtfvalues nkwebkit_wtfwhitespace nkwebkit_wtfyarrsymbol nkwebkit_yarrregularexpression pad_identify_connect pad_identify_invalid pad_identify_off pad_identify_rumble pad_port0 pad_sdl patched_libraries video_out_dialog_input video_out_flip_aftergpu video_out_flip_backlog video_out_flip_backtoback video_out_flip_controls video_out_flip_cpuflip video_out_flip_cpuflip_in_order video_out_flip_dcc video_out_flip_decode video_out_flip_deferred video_out_flip_eop video_out_flip_eop_aftergpu video_out_flip_eop_main video_out_flip_fps_limit video_out_flip_fresh video_out_flip_labels video_out_flip_labels_main video_out_flip_lifetime video_out_flip_onedevice video_out_flip_overlay video_out_flip_pacing video_out_flip_padstatus video_out_flip_present video_out_flip_ps4 video_out_flip_ps4_initial_status video_out_flip_reopen video_out_flip_resolution video_out_flip_resolution_override video_out_flip_unavailable video_out_flip_unopened video_out_flip_unregistered video_out_hdr_present video_out_hdr_probe video_out_host_display_mode video_out_host_fullscreen video_out_mouse video_out_output_mode_policy video_out_telemetry video_out_telemetry_caption windows_import_identity

## build errors
```
FAILED: [code=1] core/libs/prx/libkernel_sys/CMakeFiles/libkernel_sys.dir/AdditionalExports.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -Dlibkernel_sys_EXPORTS -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -include D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/HostStandardStreams.hpp -fzero-init-padding-bits=all -MD -MT core/libs/prx/libkernel_sys/CMakeFiles/libkernel_sys.dir/AdditionalExports.cpp.obj -MF core\libs\prx\libkernel_sys\CMakeFiles\libkernel_sys.dir\AdditionalExports.cpp.obj.d -o core/libs/prx/libkernel_sys/CMakeFiles/libkernel_sys.dir/AdditionalExports.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp: In function 'int sceKernelAllocateToolMemory_nid_no_patch()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp:2240:39: error: too few arguments to function 'int sceKernelAllocateToolMemory(int32_t, int64_t, int64_t, size_t, size_t, int, int64_t*)'
 2240 |     return sceKernelAllocateToolMemory();
      |            ~~~~~~~~~~~~~~~~~~~~~~~~~~~^~
In file included from D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/include/Api.hpp:3,
                 from D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/include/AdditionalExports.hpp:3,
                 from D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp:1:
--
FAILED: [code=1] core/libs/prx/libkernel_sys/CMakeFiles/libkernel_sys.dir/AdditionalExports.cpp.obj 
ccache C:\winlibs\mingw64\bin\g++.exe -DAPS5_ENABLE_TIMING_LOG=0 -Dlibkernel_sys_EXPORTS -ID:/a/AnyPS5/AnyPS5/core/libs -O3 -DNDEBUG -std=gnu++20 -fmacro-prefix-map=D:/a/AnyPS5/AnyPS5/= -fno-asynchronous-unwind-tables -include D:/a/AnyPS5/AnyPS5/core/libs/prx/libc/include/HostStandardStreams.hpp -fzero-init-padding-bits=all -MD -MT core/libs/prx/libkernel_sys/CMakeFiles/libkernel_sys.dir/AdditionalExports.cpp.obj -MF core\libs\prx\libkernel_sys\CMakeFiles\libkernel_sys.dir\AdditionalExports.cpp.obj.d -o core/libs/prx/libkernel_sys/CMakeFiles/libkernel_sys.dir/AdditionalExports.cpp.obj -c D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp
D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp: In function 'int sceKernelAllocateToolMemory_nid_no_patch()':
D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp:2240:39: error: too few arguments to function 'int sceKernelAllocateToolMemory(int32_t, int64_t, int64_t, size_t, size_t, int, int64_t*)'
 2240 |     return sceKernelAllocateToolMemory();
      |            ~~~~~~~~~~~~~~~~~~~~~~~~~~~^~
In file included from D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/include/Api.hpp:3,
                 from D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/include/AdditionalExports.hpp:3,
                 from D:/a/AnyPS5/AnyPS5/core/libs/prx/libkernel_sys/AdditionalExports.cpp:1:
```

## failure output
```
3938/6953 Test #3949: avplayer_http_patched_modules .............................................................................................***Failed    0.14 sec
WROTE: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-e13f09d592ed4fde/libc.exports

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-e13f09d592ed4fde/libc.prx

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-e13f09d592ed4fde/libkernel.prx

CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/AvPlayerHttpModules.cmake:42 (file):
  file COPY_FILE failed to copy

    D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libkernel_sys.prx

  to

    D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-e13f09d592ed4fde/libkernel_sys.prx

  because: No such file or directory (input)




          Start 3953: guest_avsetting_predicates
3939/6953 Test #3952: guest_av_player_streaming .................................................................................................   Passed    0.08 sec
          Start 3954: guest_avsetting_argument_checks
3940/6953 Test #3953: guest_avsetting_predicates ................................................................................................   Passed    0.11 sec
          Start 3955: guest_avsetting_not_initialized
--
 236/6953 Test #3949: avplayer_http_patched_modules .............................................................................................***Failed    0.12 sec
WROTE: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-d47944c882fe5ab5/libc.exports

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-d47944c882fe5ab5/libc.prx

OK: D:/a/AnyPS5/AnyPS5/build/core/libs/prx/libSceAvPlayer/avplayer_http_patched_modules/run-d47944c882fe5ab5/libkernel.prx

CMake Error at D:/a/AnyPS5/AnyPS5/core/libs/tests/AvPlayerHttpModules.cmake:42 (file):
  file COPY_FILE failed to copy

    D:/a/AnyPS5/AnyPS5/build/core/libs/libs/unpatched/libkernel_sys.prx

  to
6079/6953 Test #6094: exec_arguments ............................................................................................................***Failed    0.14 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 107, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 82, in main
    shutil.copy2(library, libraries / library.name)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.15.2\x64\Lib\shutil.py", line 514, in copy2
    _winapi.CopyFile2(src_, dst_, flags)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [WinError 2] The system cannot find the file specified

          Start 6095: exec_sys_ve_arguments
6080/6953 Test #6092: guest_apr_read_queries ....................................................................................................   Passed    0.25 sec
          Start 6096: exec_sys_vpe_arguments
6081/6953 Test #6093: guest_apr_archive .........................................................................................................   Passed    0.24 sec
          Start 6097: download_data_mount_declared
6082/6953 Test #6095: exec_sys_ve_arguments .....................................................................................................***Failed    0.15 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 107, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 82, in main
    shutil.copy2(library, libraries / library.name)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
--
 561/6953 Test #6094: exec_arguments ............................................................................................................***Failed    0.18 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 107, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 82, in main
    shutil.copy2(library, libraries / library.name)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.15.2\x64\Lib\shutil.py", line 514, in copy2
    _winapi.CopyFile2(src_, dst_, flags)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [WinError 2] The system cannot find the file specified

6082/6953 Test #6095: exec_sys_ve_arguments .....................................................................................................***Failed    0.15 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 107, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 82, in main
    shutil.copy2(library, libraries / library.name)
    ~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "C:\hostedtoolcache\windows\Python\3.15.2\x64\Lib\shutil.py", line 514, in copy2
    _winapi.CopyFile2(src_, dst_, flags)
    ~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [WinError 2] The system cannot find the file specified

          Start 6098: download_data_mount_none
6083/6953 Test #6096: exec_sys_vpe_arguments ....................................................................................................***Failed    0.16 sec
Traceback (most recent call last):
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 107, in <module>
    main()
    ~~~~^^
  File "D:\a\AnyPS5\AnyPS5\core\relinker\relinker\tests\test_exec_arguments.py", line 82, in main
    shutil.copy2(library, libraries / library.name)
    ~~~~
```
