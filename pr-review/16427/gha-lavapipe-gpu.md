# #16427 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47638522499
head 740bc40853 merged into main 13977ff6fb as e0775c861d; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 1938s; 20 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_gcn_memory_decode agc_gcn_scalar_decode agc_gcn_vop1_export_decode agc_shader_cache_housekeeping_plain-no-prune
result: clean
