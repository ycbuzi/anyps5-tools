# #26741 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45464364545
head cbf6d73f43 merged into main 03064c281f as 883bcb3462; runner win11-vs2026-arm64 20261115.219.1; WinLibs GCC 15.2.0
build rc 0 in 42s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 5; run 2: 99% tests passed, 15 tests failed out of 1142
failing on main too: build_changed_guest_tests empty_tls guest_module_dir guest_tls select_tests_SelectBuildTests windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): call_zero_padding
