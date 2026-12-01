# #28090 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46637589709
head 8192068b40 merged into main 184c5100c1 as ae8cddd8c2; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 707s, failed targets 0; run 1: 99% tests passed, 5 tests failed out of 7496; run 2: 99% tests passed, 6 tests failed out of 7496
failing on main too: video_out_host_fullscreen_failed_create video_out_host_fullscreen_window
new failures: agc_driver_graphics agc_graphics_profile_draw agc_shader_table_binding_growth
failed in one of the two runs only (not counted): guest_webrtc_thread

## failure output
```
2940/7496 Test #2932: agc_driver_graphics .......................................................................................................***Failed    1.50 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 500 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[gpu] always-pass depth/stencil state is rendered without a depth target (DB_DEPTH_CONTROL=0x007007b3)
[gpu] viewport depth clamp bounds [-1, 2] on a float depth target are clipped to [0, 1]: the device has no VK_EXT_depth_range_unrestricted
[gpu] layer/viewport index vertex exports are ignored (PA_CL_VS_OUT_CNTL=0x01240000)
[gpu] DCC keys of mipmapped array and 3D color targets are ignored
[gpu] no 2x2 sample location grid at sample count 2 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (the device lacks sampleRateShading)
[gpu] no 2x2 sample location grid at sample count 1 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (its pixels hold different locations)
[gpu] no 2x2 sample location grid at sample count 2 on this device: pixel (0,0)'s sample locations stand in for every pixel, and each pixel's samples are put in the guest's order at the bounds of its render passes
content-key count=0 data=0 movable=0 words=73 capacity=73 hash=3104616648828216810
content-key count=0 data=0 movable=1 words=73 capacity=73 hash=13005471110238663198
content-key count=0 data=1 movable=0 words=330 capacity=330 hash=7375867558093977573
content-key count=0 data=1 movable=1 words=73 capacity=73 hash=17512219689916994873
content-key count=1 data=0 movable=0 words=93 capacity=93 hash=9183006465116020335
content-key count=1 data=0 movable=1 words=93 capacity=93 hash=359834440900307435
content-key count=1 data=1 movable=0 words=350 capacity=350 hash=14267600842690449062
content-key count=1 data=1 movable=1 words=93 capacity=93 hash=14586607198290830056
content-key count=31 data=0 movable=0 words=423 capacity=423 hash=9866996807295432021
content-key count=31 data=0 movable=1 words=423 capacity=423 hash=12004206454343290529
content-key count=31 data=1 movable=0 words=680 capacity=680 hash=14663770951805567180
content-key count=31 data=1 movable=1 words=423 capacity=423 hash=12761706446380313818
content-key count=32 data=0 movable=0 words=434 capacity=434 hash=11732700854013592103
content-key count=32 data=0 movable=1 words=434 capacity=434 hash=17954225978732375459
content-key count=32 data=1 movable=0 words=691 capacity=691 hash=15521902229450984440
content-key count=32 data=1 movable=1 words=434 capacity=434 hash=12026124943156057910
--
   7/7496 Test #2932: agc_driver_graphics .......................................................................................................***Failed    1.54 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 496 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[gpu] always-pass depth/stencil state is rendered without a depth target (DB_DEPTH_CONTROL=0x007007b3)
[gpu] viewport depth clamp bounds [-1, 2] on a float depth target are clipped to [0, 1]: the device has no VK_EXT_depth_range_unrestricted
[gpu] layer/viewport index vertex exports are ignored (PA_CL_VS_OUT_CNTL=0x01240000)
[gpu] DCC keys of mipmapped array and 3D color targets are ignored
[gpu] no 2x2 sample location grid at sample count 2 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (the device lacks sampleRateShading)
[gpu] no 2x2 sample location grid at sample count 1 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (its pixels hold different locations)
[gpu] no 2x2 sample location grid at sample count 2 on this device: pixel (0,0)'s sample locations stand in for every pixel, and each pixel's samples are put in the guest's order at the bounds of its render passes
content-key count=0 data=0 movable=0 words=73 capacity=73 hash=3104616648828216810
content-key count=0 data=0 movable=1 words=73 capacity=73 hash=13005471110238663198
content-key count=0 data=1 movable=0 words=330 capacity=330 hash=7375867558093977573
2930/7496 Test #2921: agc_graphics_profile_draw .................................................................................................***Failed    1.47 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 501 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 9V74 80-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[guestmem] read 0 calls 0 MiB 0.0 s compare 0 calls 0 MiB 0.0 s write 0 calls 0 MiB 0.0 s write-changed 0 calls 0 MiB 0.0 s collect 0 calls 0 MiB 0.0 s verify 0 calls 0 MiB 0.0 s query 1 calls 0 MiB 0.0 s collect-memo hits 0 (0 from other threads' walks), collect epochs 0, prefetched 0 ranges (0 walked) collect-dirty 0 tracker waits 0 / 0 | arena 0x10000+0xfbffff0000 image 0x7ff66f4e0000+0x712000 forgets 0 (0 MiB) | read callers: | write callers: | read sites:
[gpu] always-pass depth/stencil state is rendered without a depth target (DB_DEPTH_CONTROL=0x007007b3)
[gpu] viewport depth clamp
```
