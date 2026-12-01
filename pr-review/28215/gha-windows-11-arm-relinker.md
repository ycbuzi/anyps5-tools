# #28215 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46637589709
head f5cfff2ea6 merged into main 184c5100c1 as bb60535153; runner win11-vs2026-arm64 20261123.225.2; WinLibs GCC 15.2.0
build rc 0 in 409s, failed targets 0; run 1: 98% tests passed, 19 tests failed out of 1172; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_FixtureBuildTests select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): autorun_exit_status call_zero_padding
