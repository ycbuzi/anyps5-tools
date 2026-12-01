# #28343 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46564239230
head 708531ad45 merged into main 75b480e9c7 as c5f66efec7; runner win11-vs2026-arm64 20261123.225.2; WinLibs GCC 15.2.0
build rc 0 in 39s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): select_tests_FixtureBuildTests windows_runpath windows_sparse_load
