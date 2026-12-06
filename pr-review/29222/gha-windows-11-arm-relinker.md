# #29222 on windows-11-arm (relinker build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47608624160
head d3b0341af4 merged into main d10e861ca2 as 185cf83b13; runner win11-vs2026-arm64 20261127.230.1; WinLibs GCC 15.2.0
build rc 0 in 407s, failed targets 0; run 1: 100% tests passed, 0 tests failed out of 2; run 2: 98% tests passed, 19 tests failed out of 1204
failing on main too: build_changed_guest_tests call_zero_padding empty_tls executable_module_imports_rejected guest_gnu_hash_import_only guest_module_dir guest_tls performance_bisect select_tests_SelectBuildTests weak_imports windows_bss windows_diagnostic_fixture_isolation windows_executable_exports windows_import_modules windows_kernel_variant_sys windows_kernel_variant_web windows_lazy_imports windows_tls_thread_pointer windows_tls_zero_fill windows_working_directory
new failures: none
failed in one of the two runs only (not counted): select_tests_FixtureBuildTests windows_runpath
