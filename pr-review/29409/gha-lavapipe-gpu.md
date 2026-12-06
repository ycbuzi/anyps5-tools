# #29409 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47698567632
head 1b859b55e3 merged into main 2c85c0108d as 5113a55091; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 1 in 533s; 36 tests (VideoOut), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["video_out_host_fullscreen_window","video_out_host_fullscreen_failed_create","video_out_flip_labels","video_out_flip_labels_main","video_out_flip_lifetime","video_out_flip_reopen","video_out_flip_controls","video_out_flip_overlay","video_out_flip_padstatus","video_out_flip_unopened","video_out_flip_ps4","video_out_flip_ps4_initial_status","video_out_flip_resolution","video_out_flip_resolution_override","video_out_flip_fresh","video_out_flip_present","video_out_flip_backtoback","video_out_flip_dcc","video_out_flip_pacing","video_out_flip_aftergpu","video_out_flip_onedevice","video_out_flip_deferred","video_out_flip_unregistered","video_out_flip_eop","video_out_flip_eop_main","video_out_flip_eop_aftergpu","video_out_flip_cpuflip","video_out_flip_fps_limit","video_out_flip_cpuflip_in_order","video_out_frame_dump_queue","video_out_frame_dump_wait","video_out_frame_dump_cpu_queue","video_out_color_space_conversion_host_write_tests","video_out_telemetry_caption"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["video_out_host_fullscreen_window","video_out_host_fullscreen_failed_create","video_out_flip_labels","video_out_flip_labels_main","video_out_flip_lifetime","video_out_flip_reopen","video_out_flip_controls","video_out_flip_overlay","video_out_flip_padstatus","video_out_flip_unopened","video_out_flip_ps4","video_out_flip_ps4_initial_status","video_out_flip_resolution","video_out_flip_resolution_override"
left out (pass without opening Vulkan, so the gate cannot check them): video_out_color_space_conversion_host_write_tests
result: regression

## gate.log (end)
```
36 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
