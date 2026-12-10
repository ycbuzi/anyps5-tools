# #30024 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48537095255
head c843df083d merged into main 1a566853b6 as 7a810443fe; runner win11-vs2026-arm64 20261207.238.1; WinLibs GCC 15.2.0
build rc 0 in 49s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 98% tests passed, 23 tests failed out of 1286
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected f16c_lowering fma_double_lowering fma_lowering guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_FixtureBuildTests weak_imports windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_named_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): windows_runpath windows_sparse_load
