# #21199 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/48267837423
head 17133d5c71 merged into main 570abbae80 as 364377cc6c; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 1577s; 5 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_oversized_scalar_buffer
result: clean
