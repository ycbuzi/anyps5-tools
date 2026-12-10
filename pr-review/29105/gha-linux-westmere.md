# #29105 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48471577392
head 1c6cb7fe49 merged into main fff28fc401 as 4a3976213d; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
74 of 1260 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 108s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 109s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1260; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering fma_double_lowering fma_lowering lane_split_lowering permute_lowering widen_broadcast_lowering
new failures: none
