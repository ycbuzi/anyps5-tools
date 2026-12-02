# #14217 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46901578090
head 98b083ca99 merged into main fc294cbbb5 as a78f4a5937; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 0 in 767s; 5 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_guarded_memory_loads agc_guarded_memory_loads_coherent_atomic_loads
result: clean
