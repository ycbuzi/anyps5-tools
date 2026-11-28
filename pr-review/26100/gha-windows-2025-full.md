# #26100 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45237883591
head 4f6d1435d4 merged into main bcc7c4de8c as 8a3bb386b6; runner win25-vs2026 20261116.315.1; WinLibs GCC 15.2.0
build rc 0 in 2285s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 6820; run 2: 99% tests passed, 2 tests failed out of 6820
failing on main too: none
new failures: vector_constant_factor_tininess
failed in one of the two runs only (not counted): agc_driver_graphics

## failure output
```
3470/6820 Test #2696: agc_driver_graphics .......................................................................................................   Passed   33.71 sec
          Start 3481: agc_linked_code_dependencies_final-code_watched
3471/6820 Test #3480: agc_linked_code_dependencies_final-code ...................................................................................   Passed    0.09 sec
          Start 3482: agc_linked_code_dependencies_final-code_stamp
3472/6820 Test #3481: agc_linked_code_dependencies_final-code_watched ...........................................................................   Passed    0.08 sec
          Start 3483: agc_linked_code_dependencies_final-row
3473/6820 Test #3482: agc_linked_code_dependencies_final-code_stamp .............................................................................   Passed    0.10 sec
          Start 3484: agc_linked_code_dependencies_final-row_watched
3474/6820 Test #3483: agc_linked_code_dependencies_final-row ....................................................................................   Passed    0.09 sec
          Start 3485: agc_linked_code_dependencies_final-row_stamp
3475/6820 Test #3484: agc_linked_code_dependencies_final-row_watched ............................................................................   Passed    0.09 sec
          Start 3486: agc_linked_code_dependencies_final-descriptor
3476/6820 Test #3485: agc_linked_code_dependencies_final-row_stamp ..............................................................................   Passed    0.10 sec
          Start 3487: agc_linked_code_dependencies_final-descriptor_watched
3477/6820 Test #2685: agc_graphics_profile_draw .................................................................................................   Passed   34.25 sec
          Start 3488: agc_linked_code_dependencies_final-descriptor_stamp
3478/6820 Test #3486: agc_linked_code_dependencies_final-descriptor .............................................................................   Passed    0.09 sec
          Start 3489: agc_linked_code_dependencies_eviction
3479/6820 Test #3487: agc_linked_code_dependencies_final-descriptor_watched .....................................................................   Passed    0.09 sec
          Start 3490: agc_linked_code_dependencies_disabled
3480/6820 Test #3488: agc_linked_code_dependencies_final-descriptor_stamp .......................................................................   Passed    0.09 sec
          Start 3491: agc_linked_code_dependencies_data-hit-verify
3481/6820 Test #3489: agc_linked_code_dependencies_eviction .....................................................................................   Passed    0.09 sec
          Start 3492: agc_linked_code_dependencies_data-hit-verify-table
3482/6820 Test #3490: agc_linked_code_dependencies_disabled .....................................................................................   Passed    0.09 sec
          Start 3493: agc_linked_code_dependencies_data-hit-verify-stale-data
--
   6/6820 Test #2696: agc_driver_graphics .......................................................................................................***Failed   36.58 sec
[time] scheduler tick raised to 0.5 ms (was 0.50 ms, now 0.50 ms, timed waits fine, timers fire 531 us late)
[src/HostCpu.cpp:220 operator()] host CPU AMD EPYC 7763 64-Core Processor: has SSE, SSE2, SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, LZCNT, BMI1, BMI2, MOVBE, CMPXCHG16B, LAHF/SAHF, AVX, AVX2, FMA, F16C, AES, PCLMULQDQ, RDRAND, RDSEED, ADX, SHA, CLFLUSHOPT, CLWB, RDPID, XSAVEOPT, XSAVEC, SSE4A, PREFETCHW, CLZERO, OS AVX state (XCR0); lacks none
[gpu] always-pass depth/stencil state is rendered without a depth target (DB_DEPTH_CONTROL=0x007007b3)
[gpu] viewport depth clamp bounds [-1, 2] on a float depth target are clipped to [0, 1]: the device has no VK_EXT_depth_range_unrestricted
[gpu] layer/viewport index vertex exports are ignored (PA_CL_VS_OUT_CNTL=0x01240000)
[gpu] DCC keys of mipmapped array and 3D color targets are ignored
[gpu] no 2x2 sample location grid at sample count 2 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (the device lacks sampleRateShading)
[gpu] no 2x2 sample location grid at sample count 1 on this device: sample locations varying between pixels take pixel (0,0)'s in every pixel (its pixels hold different locations)
[gpu] no 2x2 sample location grid at sample count 2 on this device: pixel (0,0)'s sample locations stand in for every pixel, and each pixel's samples are put in the guest's order at the bounds of its render passes
[gpu] host import of 0xfc00550000+0x10000 failed at memory type selection without host coherency (-11); falling back to copies, requested by build
[gpu] host import of 0xfc00ab0000+0x20000 failed at vkAllocateMemory (-2); falling back to copies, requested by access
[gpu] host import of 0xfc00ab0000+0x20000 failed at vkAllocateMemory (-2); falling back to copies, requested by access
3701/6820 Test #3713: vector_constant_factor_tininess ...........................................................................................***Failed    0.03 sec
f32 constant factor: v_mul_f32 v5, v6, v7 rounding toward +infinity emits no tiny product flush

          Start 3714: vector_fused_multiply_add
3702/6820 Test #3714: vector_fused_multiply_add .................................................................................................   Passed    0.03 sec
          Start 3715: vector_half_double_output_modifiers
3703/6820 Test #3715: vector_half_double_output_modifiers .......................................................................................   Passed    0.03 sec
          Start 3716: vector_mad_legacy
3704/6820 Test #3716: vector_mad_legacy .........................................................................................................   Passed    0.03 sec
          Start 3717: vector_min_max_med16
3705/6820 Te
```
