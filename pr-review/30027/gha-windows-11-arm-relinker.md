# #30027 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48563385535
head 5f20cdd139 merged into main 3bfab9599a as 447bc2e042; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 60s, failed targets 0; run 1: 98% tests passed, 26 tests failed out of 1287; run 2: 100% tests passed, 0 tests failed out of 2
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected f16c_lowering fma_double_lowering fma_lowering guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect red_zone_framer_execution select_tests_FixtureBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_sparse_load windows_tls_named_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): windows_runpath
