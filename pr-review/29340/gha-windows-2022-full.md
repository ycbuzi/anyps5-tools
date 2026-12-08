# #29340 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47984389171
head 30a53c8b4e merged into main 1a62cd6a87 as 80cae394e8; runner win22 20261129.381.1; WinLibs GCC 15.2.0
build rc 0 in 1146s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8191; run 2: 99% tests passed, 2 tests failed out of 8191
failing on main too: none
new failures: agc_graphics_profile_draw
failed in one of the two runs only (not counted): agc_driver_graphics

## failure output
```
4230/8191 Test #3345: agc_driver_graphics .......................................................................................................   Passed   40.86 sec
          Start 4241: agc_driver_color_memo_resident-dcc_enabled
4231/8191 Test #4238: agc_driver_color_memo_untracked-stencil_enabled ...........................................................................***Skipped   0.25 sec
          Start 4242: agc_driver_color_memo_resident-dcc_disabled
4232/8191 Test #4239: agc_driver_color_memo_untracked-stencil_disabled ..........................................................................***Skipped   0.26 sec
          Start 4243: agc_driver_color_memo_resident-dcc_verify
4233/8191 Test #4240: agc_driver_color_memo_untracked-stencil_verify ............................................................................***Skipped   0.26 sec
          Start 4244: agc_driver_target_memo_order_target_only
4234/8191 Test #4241: agc_driver_color_memo_resident-dcc_enabled ................................................................................***Skipped   0.24 sec
          Start 4245: agc_driver_target_memo_order_pass_only
4235/8191 Test #4242: agc_driver_color_memo_resident-dcc_disabled ...............................................................................***Skipped   0.24 sec
          Start 4246: agc_driver_target_memo_order_both
4236/8191 Test #4243: agc_driver_color_memo_resident-dcc_verify .................................................................................***Skipped   0.26 sec
          Start 4247: agc_driver_target_memo_order_both_verify_pass
4237/8191 Test #4244: agc_driver_target_memo_order_target_only ..................................................................................***Skipped   0.25 sec
          Start 4248: agc_driver_target_memo_order_both_verify_target
4238/8191 Test #4245: agc_driver_target_memo_order_pass_only ....................................................................................***Skipped   0.25 sec
          Start 4249: agc_driver_target_memo_order_both_verify
4239/8191 Test #4246: agc_driver_target_memo_order_both .........................................................................................***Skipped   0.25 sec
          Start 4250: agc_driver_target_memo_recipe_views
4240/8191 Test #4247: agc_driver_target_memo_order_both_verify_pass .............................................................................***Skipped   0.25 sec
          Start 4251: agc_driver_multisample_color_recipe
4241/8191 Test #4248: agc_driver_target_memo_order_both_verify_target ...........................................................................***Skipped   0.24 sec
          Start 4252: agc_driver_tessellation_depth_range_remap
4242/8191 Test #4252: agc_driver_tessellation_depth_range_remap .................................................................................***Skipped   0.01 sec
          Start 4253: agc_driver_readonly_resummarize
--
   4/8191 Test #3345: agc_driver_graphics .......................................................................................................***Failed    2.63 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 489 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[gpu] always-pass depth/stencil state is rendered without a depth target (DB_DEPTH_CONTROL=0x007007b3)
[gpu] viewport depth clamp bounds [-1, 2] on a float depth target are clipped to [0, 1]: the device has no VK_EXT_depth_range_unrestricted
[gpu] layer/viewport index vertex exports are ignored (PA_CL_VS_OUT_CNTL=0x01240000)
[gpu] DCC keys of mipmapped array and 3D color targets are ignored
[gpu] no 2x2 sample location grid at sample count 2 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (the device lacks sampleRateShading)
[gpu] no 2x2 sample location grid at sample count 1 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (its pixels hold different locations)
[gpu] no 2x2 sample location grid at sample count 2 on this device: pixel (0,0)'s sample locations stand in for every pixel, and each pixel's samples are put in the guest's order at the bounds of its render passes
[gpu] host import of 0xfc00ba0000+0x10000 failed at memory type selection without host coherency (-11); falling back to copies, requested by build
content-key count=0 data=0 movable=0 words=73 capacity=73 hash=3104616648828216810
content-key count=0 data=0 movable=1 words=73 capacity=73 hash=13005471110238663198
3345/8191 Test #3333: agc_graphics_profile_draw .................................................................................................***Failed    2.56 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[gpu] always-pass depth/stencil state is rendered without a depth target (DB_DEPTH_CONTROL=0x007007b3)
[guestmem] read 0 calls 0 MiB 0.0 s compare 0 calls 0 MiB 0.0 s write 0 calls 0 MiB 0.0 s write-changed 0 calls 0 MiB 0.0 s collect 0 calls 0 MiB 0.0 s verify 0 calls 0 MiB 0.0 s query 1 calls 0 MiB 0.0 s collect-memo hits 0 (0 from other threads' walks), collect epochs 0, prefetched 0 ranges (0 walked) collect-dirty 0 tracker waits 0 / 0 | arena 0x10000+0xfbffff0000 image 0x7ff63c200000+0x74000
```
