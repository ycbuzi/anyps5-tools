# #15505 on windows-2022 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46771916053
head f6c776c84f merged into main 7d3d015fee as 7ed365b6a9; runner win22 20261123.376.1; WinLibs GCC 15.2.0
build rc 0 in 468s, failed targets 0; run 1: 99% tests passed, 43 tests failed out of 7498; run 2: 99% tests passed, 41 tests failed out of 7498
failing on main too: file_streams guest_allocating_strings guest_append_writes guest_curl_transfers guest_file_vector guest_filesystem guest_fios2 guest_fios2_cache_bounds guest_fios2_directory_bounds guest_gvmp4_parser guest_hid_control guest_kernel_fcntl guest_kernel_fcntl_sync guest_kernel_fstat guest_kernel_ioctl_fionread guest_kernel_rename guest_kernel_sync guest_kernel_sys guest_kernel_sys_aio guest_kqueue guest_libc_filesystem guest_path_case guest_path_name_length guest_png_metadata_writer guest_poll guest_posix_mkdtemp guest_posix_spawn guest_rename_dot guest_select guest_socket_events guest_stream_close guest_terminal guest_truncate_extend guest_windows_permission_bits nkwebkit_wtf shader_cache_file_read video_out_host_fullscreen_failed_create video_out_host_fullscreen_window windows_file_writer_binary windows_file_writer_failure_binary windows_file_writer_failure_text windows_file_writer_text
new failures: none
failed in one of the two runs only (not counted): guest_kernel_sys_ksem
