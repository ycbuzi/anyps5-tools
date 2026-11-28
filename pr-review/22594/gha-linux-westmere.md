# #22594 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45253606457
head 70a652f101 merged into main 47d328f1c4 as ; runner ubuntu24 20261116.133.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
of  tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
not tested: conflict (stale = PR has newer commits; conflict = does not merge into main; configure-failed = see run; emulator-not-trapping / emulator-not-applied = the QEMU lane could not prove the CPU model)
