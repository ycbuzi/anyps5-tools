# #27593 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47059253974
head b5e9aa6bd1 merged into main 96401c8077 as c4f990cca4; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 38s, failed targets 0; run 1: 98% tests passed, 18 tests failed out of 1172; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_FixtureBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): call_zero_padding windows_runpath
