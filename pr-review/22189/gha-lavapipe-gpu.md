# #22189 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46327420533
head a2fcabe068 merged into main b3856362f3 as 030200a59e; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 668s; 49 tests (VideoOut), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["video_out_mouse","video_out_dialog_input","video_out_host_fullscreen","video_out_output_mode_policy","video_out_host_display_mode","video_out_window_title_update","video_out_host_fullscreen_window","video_out_host_fullscreen_failed_create","video_out_wayland_server-decoration","video_out_wayland_configure-timeout","video_out_wayland_libdecor-configure","video_out_wayland_libdecor-retry","video_out_flip_labels","video_out_flip_labels_main","video_out_flip_lifetime","video_out_flip_reopen","video_out_flip_decode","video_out_flip_controls","video_out_flip_overlay","video_out_flip_padstatus","video_out_flip_unopened","video_out_flip_ps4","video_out_flip_ps4_initial_status","video_out_flip_resolution","video_out_flip_resolution_override","video_out_flip_fresh","video_out_flip_present","video_out_flip_backtoback","video_out_flip_dcc","video_out_flip_pacing","video_out_flip_aftergpu","video_out_flip_onedevice","video_out_flip_deferred","video_out_flip_unregistered","video_out_flip_eop","video_out_flip_eop_main","video_out_flip_eop_aftergpu","video_out_flip_cpuflip","video_out_flip_fps_limit","video_out_flip_cpuflip_in_order","video_out_flip_unavailable","video_out_frame_dump_queue","video_out_frame_dump_wait","video_out_frame_dump_cpu_queue","video_out_hdr_probe","video_out_telemetry","video_out_telemetry_caption","video_out_port0_presence"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["video_out_mouse","
left out (pass without opening Vulkan, so the gate cannot check them): video_out_dialog_input video_out_flip_decode video_out_flip_unavailable video_out_hdr_probe video_out_host_display_mode video_out_host_fullscreen video_out_mouse video_out_output_mode_policy video_out_port0_presence video_out_telemetry video_out_wayland_configure-timeout video_out_wayland_libdecor-configure video_out_wayland_libdecor-retry video_out_wayland_server-decoration video_out_window_title_update
result: regression

## gate.log (end)
```
49 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
