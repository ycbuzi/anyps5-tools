# #29188 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47583592463
head f120f1e22b merged into main fcf49877e7 as 15847bb7c1; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 1433s; 5 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_gcn_ds_decode agc_gcn_vintrp_decode agc_gcn_vop2_promotion agc_gcn_vop3_modifiers
result: clean
