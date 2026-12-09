# #29903 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48267837571
head 70a1d7cb00 merged into main 570abbae80 as 64e163d6d2; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 40s, failed targets 0; run 1: 98% tests passed, 22 tests failed out of 1277; run 2: 98% tests passed, 22 tests failed out of 1277
failing on main too: call_zero_padding empty_tls executable_module_imports_rejected fma_double_lowering fma_lowering guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): select_tests_FixtureBuildTests
