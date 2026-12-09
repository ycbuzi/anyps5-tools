# #29849 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48201281295
head e885288914 merged into main dfe37e03fd as 18d7921fbc; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
73 of 1245 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 111s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 120s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1245; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering fma_double_lowering fma_lowering lane_split_lowering permute_lowering widen_broadcast_lowering
new failures: none
