# #27013 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45549817725
head 34e37c7e6e merged into main a39b73ebe0 as c02de4bfc7; runner ubuntu24 20261116.376.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
69 of 1123 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 107s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 126s, failed targets 0; run 1: 99% tests passed, 6 tests failed out of 1123; run 2: rerun of run 1 failures: 0% tests passed, 6 tests failed out of 6
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: none
