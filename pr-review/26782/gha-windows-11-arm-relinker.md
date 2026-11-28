# #26782 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45549817725
head 8d2b8dfa6d merged into main a39b73ebe0 as 5985f3db45; runner win11-vs2026-arm64 20261115.219.1; WinLibs GCC 15.2.0
build rc 0 in 38s, failed targets 0; run 1: 99% tests passed, 15 tests failed out of 1144; run 2: 99% tests passed, 13 tests failed out of 1144
failing on main too: empty_tls guest_module_dir guest_tls select_tests_SelectBuildTests windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): select_tests_FixtureBuildTests
