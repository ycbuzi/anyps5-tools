# #26663 on Linux under qemu-x86_64 -cpu SandyBridge (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/45490598303
head 5c15521244 merged into main 8203ed4a84 as 4bb11a0a3f; runner ubuntu24 20261116.376.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.18)
69 of 1121 tests under qemu-x86_64 -cpu SandyBridge; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 118s
build rc 0 in 122s, failed targets 0; run 1: 99% tests passed, 2 tests failed out of 1121; run 2: rerun of run 1 failures: 0% tests passed, 2 tests failed out of 2
failing on main too: amd64_only_converter red_zone_framer_execution
new failures: none
